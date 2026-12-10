---
layout: distill
title: Statistical Learning
description: Inference from Equilibrium and Non-Equilibrium Distributions
img: assets/img/inference.png
importance: 3
category: work
related_publications: false
giscus_comments: false
date: 2023-09-28

authors:
  - name: Sangeet. S
    url: "https://songofphysics.github.io/bio/"
    affiliations:
      name: University of Cologne

bibliography: 3_project.bib

toc:
  - name: The Ising Model as a Model of Data
  - name: Sampling with Monte Carlo
  - name: Boltzmann Learning
  - name: How Much Data Is Enough?
  - name: Learning in Time with Glauber Dynamics
  - name: A Salamander Retina
  - name: An Equilibrium Model of 160 Neurons
  - name: Neurons in Time
  - name: Running It on a GPU
  - name: Final Remarks
  - name: Further Reading

_styles: >
  .box-definition, .box-theorem {
    padding: 0.8rem 1rem;
    margin: 1.5rem 0;
    border-left: 3px solid;
    border-radius: 0 4px 4px 0;
  }
  .box-definition {
    border-left-color: #1ca9e8;
    background: rgba(28, 169, 232, 0.10);
  }
  .box-theorem {
    border-left-color: #fdbc42;
    background: rgba(253, 188, 66, 0.12);
  }
  .box-lemma {
    padding: 0.2rem 1rem;
    margin: 1.5rem 0;
    border-left: 3px solid #e53935;
  }
  [id] {
    scroll-margin-top: 4rem;
  }
  .box-definition > p:last-child,
  .box-theorem > p:last-child,
  .box-lemma > p:last-child {
    margin-bottom: 0;
  }
---

Statistical physics usually runs in one direction. Somebody hands us a model, a Hamiltonian with its fields and couplings, and we work out what it does, its magnetisation, its correlations, its phase transitions. But a lot of science runs the other way. We record what a system does, thousands of snapshots of it, and want to know which interactions produced them. That is an **inverse problem**, and the inverse Ising problem is its simplest and best understood version<d-cite key="nguyen2017inverse"></d-cite>.

Our goal on this page is a real one. A piece of salamander retina sits on an array of electrodes while a movie plays, and 160 of its neurons are recorded firing or staying silent, every 20 milliseconds, for an hour and a half<d-cite key="marre2017recording,tkacik2014searching"></d-cite>. Each neuron is either on or off, which is exactly a spin pointing up or down. So can an Ising model describe a network of real neurons? Which neurons talk to which, and does it matter that a connection in the brain has a direction while a coupling in a magnet does not? Before we can answer that, we have to learn how to infer a model at all, and we do it first on small systems where we know the right answer and can check every step.

The models and most of the parameters follow an earlier report<d-cite key="srinivasan2023statistical,berg2023statistical"></d-cite>, and every figure on this page comes from a Python package built on [PyTorch](https://pytorch.org/)<d-cite key="paszke2019pytorch"></d-cite> that runs on a CPU or an NVIDIA GPU<d-cite key="srinivasan2026statlearn"></d-cite>. The code that matters sits right after the idea it implements, so the page can be read as physics, as code, or both. The snippets are excerpts from the package, trimmed a little for reading, and each one links to its file.

---

## The Ising Model as a Model of Data

We describe the state of $N$ units, neurons or magnetic moments, by spins $s_i = \pm 1$, and a whole configuration by the vector $s = (s_1, \dots, s_N)$. For a neuron, $s_i = +1$ means it fired in a given time bin and $s_i = -1$ means it stayed silent.

<div class="box-definition" markdown="1" id="def-1-1">

**Definition 1.1.** The **Ising model** with **fields** $h_i$ and symmetric **couplings** $J_{ij} = J_{ji}$ gives every configuration the energy

$$H(s) = -\sum_{i} h_i s_i - \sum_{i \lt j} J_{ij} s_i s_j$$

and the probability

$$P(s) = \frac{1}{Z} e^{-H(s)}, \qquad Z = \sum_{s} e^{-H(s)},$$

where the **partition function** $Z$ sums over all $2^N$ configurations.

</div>

A positive field $h_i$ makes $s_i = +1$ more likely, and a positive coupling $J_{ij}$ makes spins $i$ and $j$ prefer to point the same way. The temperature of the usual Boltzmann factor has been absorbed into $h$ and $J$, since only their ratio to it matters. We write the parameters together as $\theta = (h, J)$.

It is convenient to keep $J$ as a full $N \times N$ matrix with a zero diagonal. The double sum over pairs is then half of $s^\top J s$, and the quantity every spin cares about is its **local field**

$$\Theta_i = h_i + \sum_{j} J_{ij} s_j ,$$

which for a whole batch of configurations is one matrix product ([`src/statlearn/ising.py`](https://github.com/songofphysics/MLab/blob/main/statistical_learning/src/statlearn/ising.py)). A batch is a tensor of shape `(..., N)`, so the same functions work for one configuration or a million.

```python
def local_fields(s, h, J):
    return h + s @ J.T

def energy(s, h, J):
    return -(s @ h) - 0.5 * ((s @ J) * s).sum(-1)
```

So why this particular form? Out of all the probability distributions on $2^N$ configurations, why one with fields and pairwise couplings and nothing else? There is a beautiful answer due to Jaynes<d-cite key="jaynes1957information"></d-cite>. Suppose all we trust about our data are its **magnetisations** $\langle s_i \rangle$ and its **pair correlations** $\langle s_i s_j \rangle$. We want a model that reproduces these, and otherwise assumes as little as possible, which means it should be as random as possible.

<div class="box-theorem" markdown="1" id="thm-1-1">

**Theorem 1.1 (Maximum entropy).** Among all distributions $P$ on $\lbrace -1, 1 \rbrace^N$ with prescribed averages $\langle s_i \rangle = m_i$ and $\langle s_i s_j \rangle = C_{ij}$ for $i \lt j$, the one with the largest entropy

$$S[P] = -\sum_s P(s) \ln P(s)$$

is an Ising model ([Definition 1.1](#def-1-1)), if a distribution with full support meets the constraints.

</div>

{% details Proof %}
We maximise $S[P]$ over the probabilities $P(s)$, subject to normalisation and the constraints, with Lagrange multipliers $\lambda$, $h_i$ and $J_{ij}$. The function to make stationary is

$$
\begin{aligned}
\mathcal{F} = S[P] &- \lambda \Big( \sum_s P(s) - 1 \Big) \\
&+ \sum_i h_i \Big( \sum_s P(s) s_i - m_i \Big) \\
&+ \sum_{i \lt j} J_{ij} \Big( \sum_s P(s) s_i s_j - C_{ij} \Big).
\end{aligned}
$$

Its derivative with respect to one probability $P(s)$ is

$$\frac{\partial \mathcal{F}}{\partial P(s)} = -\ln P(s) - 1 - \lambda + \sum_i h_i s_i + \sum_{i \lt j} J_{ij} s_i s_j ,$$

and setting it to zero gives

$$
\begin{aligned}
P(s) &= e^{-1-\lambda} \exp\Big( \sum_i h_i s_i + \sum_{i \lt j} J_{ij} s_i s_j \Big) \\
&= \frac{1}{Z} e^{-H(s)},
\end{aligned}
$$

with $Z = e^{1+\lambda}$ fixed by normalisation. So every stationary point in the interior of the probability simplex is an Ising model. The entropy is strictly concave in $P$ and the constraints are linear, so the feasible set is convex and an interior stationary point is the unique global maximum. If some distribution with $P(s) \gt 0$ everywhere meets the constraints, the maximum cannot sit on the boundary, because moving a little from the boundary towards that distribution raises the entropy at an infinite rate (the derivative of $-p \ln p$ at $p = 0$ is infinite) while keeping the constraints. So the maximum is interior, and it is an Ising model.
{% enddetails %}

So the Ising model is not a guess about how neurons work. It is the least committal model consistent with how often each neuron fires and how often each pair fires together. If it describes the data well, then pairwise interactions are enough, and if it doesn't, the data contain something more. That is what makes it a good first model of a neural network<d-cite key="schneidman2006weak"></d-cite>.

To find the fields and couplings, we need a measure of how well a model fits. We have $M$ samples $s^{(1)}, \dots, s^{(M)}$, assumed independent, and the natural measure is how probable the model finds them.

<div class="box-definition" markdown="1" id="def-1-2">

**Definition 1.2.** The **negative log-likelihood** (NLL) per sample of the parameters $\theta$, given data $s^{(1)}, \dots, s^{(M)}$, is

$$\mathcal{L}(\theta) = -\frac{1}{M} \sum_{k=1}^{M} \ln P_\theta\big(s^{(k)}\big).$$

**Maximum-likelihood inference** chooses the $\theta$ that minimises $\mathcal{L}$.

</div>

The smaller $\mathcal{L}$, the more probable the model finds the data. For the Ising model we can insert [Definition 1.1](#def-1-1) and pull the sums apart,

$$
\begin{aligned}
\mathcal{L}(\theta) &= \frac{1}{M} \sum_k H\big(s^{(k)}\big) + \ln Z \\
&= -\sum_i h_i \langle s_i \rangle_{D} - \sum_{i \lt j} J_{ij} \langle s_i s_j \rangle_{D} + \ln Z ,
\end{aligned}
$$

where $\langle \cdot \rangle_D$ is an average over the data. This is remarkable. However many samples we have, they enter the likelihood only through the magnetisations and pair correlations, the same averages that appeared in [Theorem 1.1](#thm-1-1). For small $N$ we can sum over all $2^N$ states and compute $\ln Z$ exactly, in a numerically stable way with `logsumexp`, which gives the exact NLL that we use below to check everything else.

```python
def log_partition(h, J):
    S = all_states(h.numel(), device=h.device, dtype=h.dtype)
    return torch.logsumexp(-energy(S, h, J), dim=0)

def nll_from_moments(h, J, m_data, C_data):
    return -(h @ m_data) - 0.5 * (J * C_data).sum() + log_partition(h, J)
```

The derivatives of $\ln Z$ are the model's own averages,

$$\frac{\partial \ln Z}{\partial h_i} = \langle s_i \rangle_\theta , \qquad \frac{\partial \ln Z}{\partial J_{ij}} = \langle s_i s_j \rangle_\theta ,$$

so the gradient of the NLL is a difference of averages.

<div class="box-theorem" markdown="1" id="thm-1-2">

**Theorem 1.2.** The gradient of the NLL of the Ising model is

$$
\begin{aligned}
\frac{\partial \mathcal{L}}{\partial h_i} &= \langle s_i \rangle_\theta - \langle s_i \rangle_D , \\
\frac{\partial \mathcal{L}}{\partial J_{ij}} &= \langle s_i s_j \rangle_\theta - \langle s_i s_j \rangle_D ,
\end{aligned}
$$

and $\mathcal{L}$ is a convex function of $\theta$. So the maximum-likelihood model, if it exists, is the one whose magnetisations and pair correlations equal those of the data, and there are no other local minima.

</div>

{% details Proof %}
Collect the parameters into one vector $\theta = (\theta_a)$ and the matching spin products into $\phi(s) = (\phi_a(s))$, so that $\phi_a$ is $s_i$ for a field and $s_i s_j$ for a coupling, and $-H(s) = \theta \cdot \phi(s)$. Then

$$\frac{\partial \ln Z}{\partial \theta_a} = \frac{1}{Z} \sum_s \phi_a(s) e^{\theta \cdot \phi(s)} = \langle \phi_a \rangle_\theta ,$$

and the NLL is $\mathcal{L} = -\theta \cdot \langle \phi \rangle_D + \ln Z$, which gives the gradient. Differentiating once more,

$$\frac{\partial^2 \mathcal{L}}{\partial \theta_a \partial \theta_b} = \frac{\partial^2 \ln Z}{\partial \theta_a \partial \theta_b} = \langle \phi_a \phi_b \rangle_\theta - \langle \phi_a \rangle_\theta \langle \phi_b \rangle_\theta ,$$

which is the covariance matrix of the $\phi_a$ under $P_\theta$. A covariance matrix is positive semidefinite, since for any vector $v$ we have $v^\top \mathrm{Cov}\, v = \mathrm{Var}(v \cdot \phi) \ge 0$. A function with a positive semidefinite Hessian everywhere is convex, so every stationary point is a global minimum, and a stationary point is exactly where the gradient vanishes, i.e., where the model averages equal the data averages.
{% enddetails %}

So learning has a clear and friendly target. Adjust the fields and couplings until the model's averages match the data's, and convexity guarantees we can't get stuck on the way. The catch is $\langle \cdot \rangle_\theta$. For five spins we can sum over all 32 states, but for 160 neurons there are $2^{160} \approx 10^{48}$ of them, so we need another way to compute averages under the model.

---

## Sampling with Monte Carlo

We can't sum over all configurations, but we can draw a representative set of them and average over that. The classic way to draw samples from $P(s) \propto e^{-H(s)}$ is a Markov chain that wanders through configurations in such a way that, after a while, it visits each one with exactly the right probability<d-cite key="metropolis1953equation"></d-cite>.

<div class="box-definition" markdown="1" id="def-1-3">

**Definition 1.3.** One **Metropolis step** picks a spin $i$ at random and proposes to flip it. The flip changes the energy by

$$\Delta E_i = 2 s_i \Theta_i ,$$

and it is accepted with probability $\min\big(1, e^{-\Delta E_i}\big)$. Otherwise the spin stays as it is. A **sweep** is $N$ such steps, so that every spin gets on average one chance to flip.

</div>

Flips that lower the energy always happen, and flips that raise it happen sometimes, less often the more they cost. The rule satisfies **detailed balance** with the Boltzmann distribution,

$$P(s)\, W(s \to s^\prime) = P(s^\prime)\, W(s^\prime \to s),$$

where $W$ is the probability of a move, and that is what makes $P$ the distribution the chain settles into. And the energy change needs only the local field of one spin, which costs $O(N)$ rather than the $O(N^2)$ of computing two energies.

We can do better still. After a flip of spin $i$, the local field of every other spin $k$ changes by $J_{ki} \Delta s_i$, and nothing else changes, so we keep all the local fields up to date as we go. And we never run one chain. We run a thousand or a hundred thousand independent chains side by side, stored as the rows of one tensor, so that every step of every chain happens in the same handful of tensor operations. That is what keeps a GPU busy. The sweep is the heart of the package ([`src/statlearn/mcmc.py`](https://github.com/songofphysics/MLab/blob/main/statistical_learning/src/statlearn/mcmc.py)).

```python
class MetropolisChains:
    def __init__(self, h, J, n_chains, *, generator, spins=None):
        self.generator = generator
        if spins is None:
            spins = random_spins((n_chains, h.numel()), generator=generator, device=h.device, dtype=h.dtype)
        self.s = spins.clone()
        self._rows = torch.arange(self.s.shape[0], device=h.device)
        self.set_params(h, J)

    def set_params(self, h, J):
        """Use new fields and couplings; the chains keep their current spins."""
        # ... (checks that J is symmetric with a zero diagonal)
        self.h, self.J = h, J
        self._refresh_fields()

    def _refresh_fields(self):
        self.theta = self.h + self.s @ self.J

    @torch.no_grad()
    def sweep(self, n_sweeps=1):
        C, N = self.s.shape
        g, dev, dt = self.generator, self.s.device, self.s.dtype
        self._refresh_fields()
        for _ in range(n_sweeps):
            # All random numbers of one sweep at once: fewer, larger launches.
            sites = torch.randint(0, N, (N, C), generator=g, device=dev)
            u = torch.rand((N, C), generator=g, device=dev, dtype=dt)
            for step in range(N):
                i = sites[step]
                s_i = self.s[self._rows, i]
                dE = 2.0 * s_i * self.theta[self._rows, i]
                accept = u[step] < torch.exp(-dE)
                ds = torch.where(accept, -2.0 * s_i, torch.zeros_like(s_i))  # change of s_i (0 if rejected)
                self.s[self._rows, i] = s_i + ds
                self.theta += ds[:, None] * self.J[i]  # J symmetric: row i = column i
        return self.s
```

Each step picks a different random spin in every chain, which is why the code indexes with `self._rows` and a vector of sites `i`. The test `u < exp(-dE)` is the acceptance probability $\min(1, e^{-\Delta E})$ in disguise, since a uniform random number is always below 1. The local fields are recomputed from scratch at the start of every call, so the rounding errors of the incremental updates never pile up. Averages come straight from the chains, summing $s$ and $s^\top s$ over sweeps and chains, so no configuration has to be stored.

```python
    @torch.no_grad()
    def moments(self, n_per_chain=1, *, thin=1):
        N = self.n_spins
        m = torch.zeros(N, device=self.s.device, dtype=self.s.dtype)
        C = torch.zeros((N, N), device=self.s.device, dtype=self.s.dtype)
        for _ in range(n_per_chain):
            s = self.sweep(thin)
            m += s.sum(0)
            C += s.T @ s
        n = n_per_chain * self.n_chains
        return m / n, C / n
```

A chain started from a random configuration needs time to forget where it started, and only after that does it sample the right distribution. How long is "a while"? For five spins we don't have to guess, because the exact averages are known. The script [`scripts/equilibration.py`](https://github.com/songofphysics/MLab/blob/main/statistical_learning/scripts/equilibration.py) draws a random target, with fields from a standard normal distribution and couplings from a normal distribution of standard deviation $1/N$, starts 10,000 chains from random states, and watches their average magnetisation sweep by sweep.

```python
h = ising.random_fields(N, generator=gen, device=dev, dtype=dt)
J = ising.random_couplings(N, generator=gen, device=dev, dtype=dt)
m_exact, C_exact = ising.exact_moments(h, J)

chains = mcmc.MetropolisChains(h, J, args.chains, generator=gen)
m_metro = [chains.s.mean(0)]
for _ in range(args.sweeps):
    m_metro.append(chains.sweep(1).mean(0))
```

{% include figure.liquid path="assets/img/projects/statistical_learning/equilibration.png" class="img-fluid" zoomable=true caption="Equilibration of $N = 5$ spins with random fields and couplings. (a) The magnetisation of each spin, averaged over 10,000 Metropolis chains started from random states, against the number of sweeps. The dashed lines are the exact values from all 32 states. (b) The same for parallel Glauber dynamics with asymmetric couplings (see the section on Glauber dynamics), against its exact stationary state. (c) The RMS error of the magnetisations and pair correlations estimated from the time average of a single chain over $n$ sweeps, after 100 sweeps of burn-in, over 1,000 chains, against $n^{-1/2}$ (dashed)." %}

The chains reach the exact magnetisations within about five sweeps, and after that they only fluctuate around them. Once a chain is in equilibrium, the error of its time average falls like $n^{-1/2}$ in the number of samples $n$, as the law of large numbers promises, so halving the number of samples should raise the error by $\sqrt{2} \approx 1.41$. The measured factor is $1.45$.

---

## Boltzmann Learning

Now we put the two pieces together. [Theorem 1.2](#thm-1-2) gives the gradient of the NLL, the chains give us the model averages it needs, and we simply walk downhill.

<div class="box-definition" markdown="1" id="def-1-4">

**Definition 1.4.** **Boltzmann learning** updates the parameters by gradient descent with a **learning rate** $\eta \gt 0$,

$$
\begin{aligned}
h_i &\leftarrow h_i + \eta \big( \langle s_i \rangle_D - \langle s_i \rangle_\theta \big), \\
J_{ij} &\leftarrow J_{ij} + \eta \big( \langle s_i s_j \rangle_D - \langle s_i s_j \rangle_\theta \big),
\end{aligned}
$$

with the model averages $\langle \cdot \rangle_\theta$ estimated by Monte Carlo sampling.

</div>

This is the learning rule of the **Boltzmann machine**<d-cite key="ackley1985learning"></d-cite>, and it reads nicely in words. If a neuron fires more often in the data than in the model, raise its field. If two neurons fire together more often in the data than in the model, strengthen their coupling.

The costly part is the sampling. We could start fresh chains at every learning step and wait for them to equilibrate, but that throws away a lot of work, because one learning step changes the parameters only a little, and a chain that was in equilibrium for the old parameters is already close to equilibrium for the new ones. So we keep the chains running from one step to the next, and after each update we give them just one sweep to catch up. This trick is called **persistent contrastive divergence**<d-cite key="tieleman2008training"></d-cite>, and it makes each learning step cost one sweep instead of hundreds ([`src/statlearn/learn.py`](https://github.com/songofphysics/MLab/blob/main/statistical_learning/src/statlearn/learn.py)).

```python
def boltzmann_learn(m_data, C_data, *, eta, iterations, n_chains=1000, sweeps_per_iter=1,
                    samples_per_chain=1, burn_in=500, init="random", h0=None, J0=None,
                    generator, eta_final=None, average_last=0,
                    # ... (options for monitoring the learning)
                    ):
    N = m_data.numel()
    # ... (starting parameters h, J from h0, J0 or from init)
    chains = MetropolisChains(h, J, n_chains, generator=generator)
    chains.sweep(burn_in)

    decay = 1.0 if eta_final is None else (eta_final / eta) ** (1.0 / max(iterations - 1, 1))
    h_avg, J_avg = torch.zeros_like(h), torch.zeros_like(J)
    for it in range(1, iterations + 1):
        rate = eta * decay ** (it - 1)
        m_model, C_model = chains.moments(samples_per_chain, thin=sweeps_per_iter)
        dm = m_data - m_model
        dC = C_data - C_model
        h = h + rate * dm
        J = (J + rate * dC).fill_diagonal_(0.0)
        J = 0.5 * (J + J.T)  # keep exactly symmetric despite rounding
        chains.set_params(h, J)
        if it > iterations - average_last:
            h_avg += h / average_last
            J_avg += J / average_last
        # ... (record the NLL and the size of the gradient)

    if average_last > 0:
        h, J = h_avg, 0.5 * (J_avg + J_avg.T)
    return LearnResult(h, J, history, time.perf_counter() - t0)
```

The two options `eta_final` and `average_last` stay off for now. We will need them for the retina.

Our test problem is the same kind of random target with $N = 5$. From it we draw $M = 10{,}000$ training samples, one from each of 10,000 equilibrated chains, and keep only their magnetisations and pair correlations. A Boltzmann machine with 1,000 persistent chains then learns from a random starting point, at three learning rates, five independent runs each ([`scripts/learning_rates.py`](https://github.com/songofphysics/MLab/blob/main/statistical_learning/scripts/learning_rates.py)). Because $N$ is small, we can also find the true minimum $\mathcal{L}_{\min}$ of the NLL for these data, with exact averages and a standard optimiser (L-BFGS), and plot how far above it the learning is.

```python
data = training_data(h_t, J_t, args.samples, generator=gen)
m_d, C_d = stats.moments(data)
h_ml, J_ml, nll_min = learn.exact_boltzmann_fit(m_d, C_d)

h0, J0 = learn.initial_parameters(N, "random", generator=gen, device=dev, dtype=dt)
for eta in args.rates:
    for r in range(args.runs):
        res = learn.boltzmann_learn(m_d, C_d, eta=eta, iterations=args.iterations, n_chains=args.chains,
                                    h0=h0, J0=J0, generator=gen, exact=True)
```

{% include figure.liquid path="assets/img/projects/statistical_learning/learning_rates_nll.png" class="img-fluid" zoomable=true caption="Boltzmann learning of a random $N = 5$ model from $M = 10{,}000$ samples, with 1,000 persistent chains and one sweep per iteration. The exact NLL above its minimum for these data, against the iteration, for three learning rates. Lines are the median of 5 independent runs from the same starting point and the shaded bands their full range." %}

The larger the learning rate, the faster the NLL falls at first, which is no surprise. But each run then stops falling and fluctuates around a floor, and the floor is higher for larger $\eta$. Averaged over the last quarter of the 2,000 iterations, the excess NLL is $2.5 \times 10^{-4}$ for $\eta = 0.05$, $5.1 \times 10^{-4}$ for $\eta = 0.1$ and $3.5 \times 10^{-3}$ for $\eta = 0.5$. The floor comes from the Monte Carlo noise. The model averages come from 1,000 samples, so they carry an error of a few percent, and every step moves the parameters by $\eta$ times that error. A small learning rate averages the noise over many steps, a large one follows it.

{% include figure.liquid path="assets/img/projects/statistical_learning/learning_rates_params.png" class="img-fluid" zoomable=true caption="The fields (a) and couplings (b) learned in the first run at each learning rate of the previous figure, after 2,000 iterations, against the true values of the target. The dashed line marks perfect inference." %}

All three learning rates recover the fields and couplings of the target well, so for five spins the choice is a trade between speed and precision. That trade will come back with a vengeance for 160 neurons.

---

## How Much Data Is Enough?

Even a perfect optimiser can only find the parameters that best explain the data we have, and a finite sample doesn't pin them down exactly. So there are two sources of error. One is the **statistical error** of maximum likelihood itself, which shrinks as we collect more samples, and the other is the extra noise of Boltzmann learning, which comes from the chains. The script [`scripts/sample_sizes.py`](https://github.com/songofphysics/MLab/blob/main/statistical_learning/scripts/sample_sizes.py) separates them. For training sets from $M = 300$ to $300{,}000$ samples, four independent sets each, it compares the couplings from Boltzmann learning ($\eta = 0.05$, 2,000 iterations, 1,000 chains) with the exact maximum-likelihood couplings for the same data.

```python
for M in args.sizes:
    for d in range(args.datasets):
        data = training_data(h_t, J_t, M, generator=gen)
        m_d, C_d = stats.moments(data)
        h_ml, J_ml, nll_min = learn.exact_boltzmann_fit(m_d, C_d)
        res = learn.boltzmann_learn(m_d, C_d, eta=args.eta, iterations=args.iterations, n_chains=args.chains,
                                    h0=h0, J0=J0, generator=gen, exact=True)
        err_bm[a, d], err_ml[a, d] = rms(res.J), rms(J_ml)
```

{% include figure.liquid path="assets/img/projects/statistical_learning/sample_sizes.png" class="img-fluid" zoomable=true caption="The effect of the number of training samples $M$ for a random $N = 5$ model. (a) The NLL above its minimum during Boltzmann learning ($\eta = 0.05$, 1,000 chains) for three sizes of the training set. (b) The couplings learned in those runs against the true ones. (c) The RMS error of the couplings against $M$, for Boltzmann learning and for the exact maximum-likelihood fit to the same data. Markers are means over 4 independent training sets, with error bars of one standard error, and the dashed line is $\propto M^{-1/2}$." %}

Up to about $M = 3 \times 10^4$ the two errors are the same, and both fall like $M^{-1/2}$. There the Boltzmann machine is as good as exact maximum likelihood, and the limit is the data. Beyond that, the exact fit keeps improving while the Boltzmann machine levels off between $5 \times 10^{-3}$ and $10^{-2}$, the noise floor of its 1,000 chains that we met in the previous section. More data only helps if the chains are good enough to resolve what the data say, and to push the floor down we would need more chains or a smaller learning rate.

---

## Learning in Time with Glauber Dynamics

So far every sample was an independent snapshot. But the retina is recorded as a movie, one frame every 20 milliseconds, and a neuron that fires now affects what other neurons do in the next frame. Interactions in the brain also have a direction. Neuron $j$ can excite neuron $i$ without $i$ doing anything to $j$, so the couplings need not be symmetric, and an asymmetric $J$ has no energy function and no Boltzmann distribution. What it does have is dynamics<d-cite key="glauber1963time"></d-cite>.

<div class="box-definition" markdown="1" id="def-1-5">

**Definition 1.5.** In **parallel Glauber dynamics**, all spins are updated at once, independently, given the previous state. The local field is

$$\Theta_i(t) = h_i + \sum_j J_{ij} s_j(t),$$

with any real matrix $J$, and spin $i$ takes the value $s_i(t+1) = \pm 1$ with probability

$$P\big(s_i(t+1) \mid s(t)\big) = \frac{e^{s_i(t+1) \Theta_i(t)}}{2 \cosh \Theta_i(t)} .$$

The probability of a whole new state is the product of these $N$ factors. This is the **kinetic Ising model**.

</div>

Read $J_{ij}$ as the influence of neuron $j$ at one time on neuron $i$ at the next. The probability that $s_i(t+1) = +1$ is $\sigma(2\Theta_i)$, where $\sigma(x) = 1/(1 + e^{-x})$ is the logistic function, which is how the code draws the new spins ([`src/statlearn/mcmc.py`](https://github.com/songofphysics/MLab/blob/main/statistical_learning/src/statlearn/mcmc.py)). A whole time series of many independent chains is the same step in a loop, keeping every state, because learning needs single-step transitions.

```python
@torch.no_grad()
def glauber_step(s, h, J, *, generator):
    theta = h + s @ J.T
    u = torch.rand(s.shape, generator=generator, device=s.device, dtype=s.dtype)
    return torch.where(u < torch.sigmoid(2.0 * theta), 1.0, -1.0).to(s.dtype)

@torch.no_grad()
def glauber_series(h, J, n_steps, *, n_chains=1, burn_in=0, generator):
    N = h.numel()
    s = random_spins((n_chains, N), generator=generator, device=h.device, dtype=h.dtype)
    for _ in range(burn_in):
        s = glauber_step(s, h, J, generator=generator)
    out = torch.empty((n_steps, n_chains, N), device=h.device, dtype=h.dtype)
    for t in range(n_steps):
        out[t] = s
        s = glauber_step(s, h, J, generator=generator)
    return out
```

These dynamics also settle into a stationary distribution, and for five spins we can find it exactly as the eigenvector with eigenvalue 1 of the $32 \times 32$ transition matrix. Panel (b) of the [equilibration figure](#sampling-with-monte-carlo) shows parallel Glauber chains with asymmetric couplings reaching it in two or three steps.

Now comes the pleasant surprise. Given a time series, the probability of each transition is a product of the simple factors above, with no partition function anywhere, because each factor is normalised on its own by its $2 \cosh \Theta_i$.

<div class="box-theorem" markdown="1" id="thm-1-3">

**Theorem 1.3.** For $M$ observed transitions $s(t) \to s(t+1)$, the NLL per transition of the kinetic Ising model is

$$
\begin{aligned}
\mathcal{L}(\theta) = -\frac{1}{M} \sum_t \sum_i \Big[ & s_i(t+1) \Theta_i(t) \\
& - \ln 2 \cosh \Theta_i(t) \Big],
\end{aligned}
$$

its gradient is

$$
\begin{aligned}
\frac{\partial \mathcal{L}}{\partial h_i} &= -\frac{1}{M} \sum_t \Big[ s_i(t+1) - \tanh \Theta_i(t) \Big], \\
\frac{\partial \mathcal{L}}{\partial J_{ij}} &= -\frac{1}{M} \sum_t \Big[ s_i(t+1) - \tanh \Theta_i(t) \Big] s_j(t),
\end{aligned}
$$

and $\mathcal{L}$ is convex in $(h, J)$.

</div>

{% details Proof %}
Taking $-\ln$ of the product in [Definition 1.5](#def-1-5) and averaging over the transitions gives $\mathcal{L}$. For the gradient, note that $\Theta_i(t)$ depends on $h_i$ with derivative 1 and on $J_{ij}$ with derivative $s_j(t)$, and on no other parameter. The derivative of one term with respect to $\Theta_i(t)$ is

$$\frac{\partial}{\partial \Theta} \Big[ s \Theta - \ln 2 \cosh \Theta \Big] = s - \tanh \Theta ,$$

and the chain rule gives the two formulas. For convexity, the function $f(\Theta) = \ln 2 \cosh \Theta - s \Theta$ has $f^{\prime\prime}(\Theta) = 1 - \tanh^2 \Theta \gt 0$, so it is convex in $\Theta$. Each $\Theta_i(t)$ is a linear function of the parameters, a convex function of a linear function is convex, and a sum of convex functions is convex.
{% enddetails %}

The gradient has a nice reading. $\tanh \Theta_i(t)$ is the model's prediction for the average of $s_i(t+1)$, so $s_i(t+1) - \tanh \Theta_i(t)$ is its prediction error, and the coupling $J_{ij}$ moves in proportion to how much that error correlates with $s_j(t)$. And there is no Monte Carlo at all. The likelihood and its gradient are exact sums over the data, two matrix products in all ([`src/statlearn/learn.py`](https://github.com/songofphysics/MLab/blob/main/statistical_learning/src/statlearn/learn.py)).

```python
def glauber_nll(S0, S1, h, J):
    theta = h + S0 @ J.T
    log2cosh = torch.logaddexp(theta, -theta)  # stable ln(2 cosh x)
    return -(S1 * theta - log2cosh).sum(-1).mean()

def glauber_gradient(S0, S1, h, J):
    theta = h + S0 @ J.T
    r = S1 - torch.tanh(theta)  # (M, N) prediction errors
    M = S0.shape[0]
    return -r.mean(0), -(r.T @ S0) / M
```

Here `S0` holds the states $s(t)$ as rows and `S1` the states one step later. The function that pairs them up never crosses from one chain to another, or later from one showing of the movie to the next ([`src/statlearn/stats.py`](https://github.com/songofphysics/MLab/blob/main/statistical_learning/src/statlearn/stats.py)).

```python
def series_pairs(series):
    if series.ndim == 2:
        series = series[:, None, :]
    N = series.shape[-1]
    return series[:-1].reshape(-1, N), series[1:].reshape(-1, N)
```

The script [`scripts/glauber_synthetic.py`](https://github.com/songofphysics/MLab/blob/main/statistical_learning/scripts/glauber_synthetic.py) draws a random target with $N = 5$ and asymmetric couplings, in which every $J_{ij}$ with $i \ne j$ is drawn independently, generates a series of $T = 100{,}000$ steps, and learns it back by gradient descent from zero couplings.

```python
h_t = ising.random_fields(N, generator=gen, device=dev, dtype=dt)
J_t = ising.random_couplings(N, symmetric=False, generator=gen, device=dev, dtype=dt)
S0, S1 = time_series(h_t, J_t, args.steps, generator=gen)
h_ml, J_ml, nll_min = learn.exact_glauber_fit(S0, S1)
for eta in args.rates:
    res = learn.glauber_learn(S0, S1, eta=eta, iterations=args.iterations, init="zero")
```

{% include figure.liquid path="assets/img/projects/statistical_learning/glauber_synthetic.png" class="img-fluid" zoomable=true caption="Learning a kinetic Ising model with $N = 5$ and asymmetric couplings from a Glauber time series. (a) The learned fields and couplings against the true ones, from $T = 100{,}000$ steps. (b) The NLL above its exact minimum for these data during gradient descent, for three learning rates. (c) The RMS error of the maximum-likelihood couplings against the length $T$ of the series. Markers are means over 4 independent series, with error bars of one standard error, and the dashed line is $\propto T^{-1/2}$." %}

Without Monte Carlo noise, there is no floor. Gradient descent converges all the way to the minimum, down to the rounding errors of double precision, and the only thing that limits how well we know the couplings is the length of the series. That error falls like $T^{-1/2}$, just as for the equilibrium model.

---

## A Salamander Retina

Time for real data. The recording was made by Marre, Tkačik, Berry and colleagues, who placed a piece of salamander retina on a dense array of electrodes and showed it the same 19-second natural movie 297 times in a row<d-cite key="tkacik2014searching"></d-cite>. Spikes were sorted into individual neurons and binned in 20 ms intervals, which gives 953 time bins per showing. The dataset we use has 160 of those neurons and is in the public domain<d-cite key="marre2017recording"></d-cite>. In all it is a $160 \times 283{,}041$ table of zeros and ones, 1 if the neuron fired in that bin, and we turn each entry into a spin with $s = 2b - 1$ ([`src/statlearn/data.py`](https://github.com/songofphysics/MLab/blob/main/statistical_learning/src/statlearn/data.py)).

```python
def load_spins(path=None, *, device=None, dtype=torch.float32):
    bits = load_bits(path)
    s = torch.from_numpy(bits.T.astype(np.int8)).to(device=device, dtype=dtype) * 2 - 1
    return s.reshape(N_REPEATS, BINS_PER_REPEAT, N_NEURONS)
```

The result is a tensor of shape $(297, 953, 160)$, one time series per showing. These neurons are quiet. On average only 3.6% of them fire in a given bin, so a typical magnetisation is about $-0.93$, and most of the interesting information sits in the rare moments when several fire together.

The most important thing to do with real data is to keep some of it away from the model. A model with $160 + 12{,}720$ parameters can fit many things, and the only honest test of whether it learned something about the retina, rather than about our particular sample, is how it does on data it has never seen. So we train on the first 149 showings of the movie and test on the other 148. Whole showings stay together, so every time series stays intact and both halves see the same movie. For the equilibrium model every time bin is a sample, and for the kinetic model we take the transitions inside each showing, leaving out the jump from the last bin of one showing to the first bin of the next, which is not a time step at all.

```python
def train_test_split(spins, n_train_repeats=149):
    return spins[:n_train_repeats], spins[n_train_repeats:]

def as_samples(spins):
    return spins.reshape(-1, spins.shape[-1])

def as_transitions(spins):
    S0 = spins[:, :-1].reshape(-1, spins.shape[-1])
    S1 = spins[:, 1:].reshape(-1, spins.shape[-1])
    return S0, S1
```

That leaves 141,997 training samples and 141,044 test samples, or 141,848 and 140,896 transitions.

There is a useful yardstick hiding in this split. The two halves are two independent recordings of the same retina watching the same movie, so they differ only by chance. How well the training half predicts the test half is the best any model fitted to the training half can hope to do, and we call it the **noise level**.

---

## An Equilibrium Model of 160 Neurons

We now fit the Ising model of [Definition 1.1](#def-1-1) to the training half, treating every time bin as an independent snapshot. With 160 spins two things become harder than for five. We can no longer compute the NLL, so we need another way to watch the learning, and the learning itself turns out to be delicate.

**Watching the learning.** The NLL needs $Z$, but a closely related quantity doesn't. Fix all neurons but one. The probability of the remaining one is again a logistic function of its local field, since only the terms containing $s_i$ survive in $P(s_i \mid \text{rest})$.

<div class="box-definition" markdown="1" id="def-1-6">

**Definition 1.6.** For an Ising model with symmetric couplings and zero diagonal, the probability of spin $i$ given all the others is

$$P\big(s_i = +1 \mid s_{\setminus i}\big) = \frac{e^{\Theta_i}}{2 \cosh \Theta_i} = \sigma(2\Theta_i).$$

The **missing-spin log-loss** of a sample is

$$-\sum_i \ln P\big(s_i \mid s_{\setminus i}\big),$$

the total surprise of the model when it predicts each spin from the other $N - 1$, averaged over the samples. It is the negative logarithm of the **pseudo-likelihood**.

</div>

It answers a natural question. If we hide one neuron, how well does the model guess what it did from what the other 159 did? Unlike the NLL it is cheap to compute, and it is a sensible measure of fit in its own right<d-cite key="aurell2012inverse"></d-cite> ([`src/statlearn/ising.py`](https://github.com/songofphysics/MLab/blob/main/statistical_learning/src/statlearn/ising.py)).

```python
def conditional_up(s, h, J):
    return torch.sigmoid(2.0 * local_fields(s, h, J))

def pseudo_nll(s, h, J):
    theta = local_fields(s, h, J)
    # ln sigma(2 s theta), computed stably
    return -torch.nn.functional.logsigmoid(2.0 * s * theta).sum(-1).mean()
```

**Making the learning work.** With $N = 160$ the model averages are much noisier, because $12{,}720$ correlations are estimated from the same chains, and a constant learning rate fails both ways. At $\eta = 0.5$ the learning diverges, and at $\eta = 0.05$ it never settles. Two standard remedies from stochastic optimisation fix this. The learning rate falls geometrically, from $0.05$ to $0.005$ over 3,000 iterations, so that the first steps are bold and the last ones careful. And the parameters we keep are not the last ones but their average over the last third of the run, which cancels most of the jitter that the noise leaves in them, a trick known as **Polyak averaging**<d-cite key="polyak1992acceleration"></d-cite>. Learning starts from independent neurons, with $J = 0$ and the fields $h_i = \operatorname{artanh} \langle s_i \rangle_D$ that reproduce the firing rates exactly, and uses 2,000 persistent chains ([`scripts/salamander_equilibrium.py`](https://github.com/songofphysics/MLab/blob/main/statistical_learning/scripts/salamander_equilibrium.py)).

```python
spins = data.load_spins(device=dev, dtype=dt)
train, test = (data.as_samples(x) for x in data.train_test_split(spins))
m_d, C_d = stats.moments(train)

res = learn.boltzmann_learn(
    m_d, C_d, eta=args.eta, eta_final=args.eta_final, iterations=args.iterations, n_chains=args.chains,
    average_last=args.iterations // 3, init="independent", generator=gen, exact=False,
    data_samples=sub_train, record_every=20, progress=progress,
)
h, J = res.h, res.J
```

{% include figure.liquid path="assets/img/projects/statistical_learning/salamander_equilibrium_learning.png" class="img-fluid" zoomable=true caption="Boltzmann learning of the 160-neuron Ising model (2,000 persistent chains, $\eta$ falling from 0.05 to 0.005 over 3,000 iterations). The missing-spin log-loss per time bin, summed over all neurons, on 20,000 training samples (solid), with the final model on the test data (dotted) and independent neurons on the test data (dashed) for comparison." %}

The run takes about three minutes on a CPU. The missing-spin log-loss falls steadily from that of independent neurons and ends at $16.76$ nats per time bin on the test data, against $23.12$ for independent neurons. So knowing the other neurons removes more than a quarter of our uncertainty about each one. The gap between training and test, about half a nat, is the price of fitting 12,880 parameters to a finite sample.

**Testing the model.** We draw 100,000 configurations from the fitted model, 50 from each of 2,000 chains, two sweeps apart, and compare them with the test data. The magnetisations and pair correlations are what the model was fitted to, though on the training half. As a test of something it was _not_ fitted to, we also look at triplets. A raw average like $\langle s_i s_j s_k \rangle$ is dominated by the firing rates, so we use the fluctuations $\delta s_i = s_i - \langle s_i \rangle$ and the **connected correlations** $\langle \delta s_i \delta s_j \rangle$ and $\langle \delta s_i \delta s_j \delta s_k \rangle$, which vanish for independent neurons and so measure genuine collective behaviour.

There are $\binom{160}{3} = 669{,}920$ distinct triplets. Looping over them and over 140,000 samples one by one would take forever, but for a fixed $i$ the whole slice $T_{ijk}$ is one matrix product of the samples weighted by $s_i$, so the full tensor takes 160 matrix products ([`src/statlearn/stats.py`](https://github.com/songofphysics/MLab/blob/main/statistical_learning/src/statlearn/stats.py)).

```python
def triplet_correlation(S):
    M, N = S.shape
    T = torch.empty((N, N, N), device=S.device, dtype=S.dtype)
    for i in range(N):
        T[i] = (S * S[:, i : i + 1]).T @ S / M
    return T

def connected_triplet(S):
    return triplet_correlation(S - magnetisation(S))
```

Subtracting the mean before multiplying turns raw moments into connected ones, since $\langle \delta s_i \delta s_j \delta s_k \rangle$ is just the third moment of the centred spins.

{% include figure.liquid path="assets/img/projects/statistical_learning/salamander_equilibrium.png" class="img-fluid" zoomable=true caption="The 160-neuron Ising model against the test half of the recording. (a) Magnetisations, (b) connected pair correlations, (c) connected triplet correlations of all 669,920 triplets, shown as a density, from 100,000 model samples. The text gives the correlation coefficient $r$ between model and test data, and in brackets between the training and test halves of the data, the noise level. (d) The missing-spin test on the test data. Predictions $P(s_i = +1 \mid \text{rest})$ of the Ising model and of independent neurons are binned on a log scale, and each marker is the observed frequency of firing in that bin, with binomial error bars (mostly smaller than the markers)." %}

These are the numbers behind the figure, model against test data, with the noise level in brackets.

|                    | correlation $r$ | RMS difference                              |
| ------------------ | --------------- | ------------------------------------------- |
| magnetisations     | $0.993$ (0.994) | $7.8 \times 10^{-3}$ ($6.8 \times 10^{-3}$) |
| connected pairs    | $0.980$ (0.988) | $2.4 \times 10^{-3}$ ($1.7 \times 10^{-3}$) |
| connected triplets | $0.844$ (0.964) | $1.9 \times 10^{-3}$ ($6.0 \times 10^{-4}$) |

The firing rates and pair correlations match the unseen data almost as well as the other half of the recording does, which is the most a model can do. The triplets are the real test, since the model knows nothing about them. A correlation of $0.84$ shows that pairwise couplings capture most of the three-neuron structure, but not all of it. The model's triplets are systematically a little too large, which you can see in panel (c) as a cloud tilted above the diagonal, and the halves of the data agree with each other far better than the model agrees with either. So there is collective behaviour beyond pairs in the retina, a result found with much more care in the original study<d-cite key="tkacik2014searching"></d-cite>.

<span id="rem-1-1"></span>**Remark 1.1.** Panel (d) shows something the averages hide. Independent neurons can only predict each neuron's overall firing rate, so all their predictions sit between about $10^{-3}$ and $0.1$, and they are well calibrated but vague. The Ising model spreads its predictions from below $10^{-3}$ to almost 1, and when it is confident a neuron will fire, the neuron mostly does. But at the bottom end it is overconfident. Where it predicts a firing probability of $3 \times 10^{-4}$, the neurons actually fire about six times as often. A strongly negative local field, built from many silent neighbours, tells the model a neuron is surely silent, and the retina, driven by the movie as well as by its neighbours, does not always agree.

---

## Neurons in Time

Now we treat the recording as what it is, a time series, and fit the kinetic Ising model of [Definition 1.5](#def-1-5) to the transitions of the training half. We compare four models. **Independent** neurons have $J = 0$, which is the baseline. **Symmetric** couplings force $J_{ij} = J_{ji}$, **asymmetric** couplings let every $J_{ij}$ be free, and the fourth model also allows **self-couplings** $J_{ii}$, the influence of a neuron's own previous state. The symmetric model is fitted by symmetrising the gradient at each step, which is gradient descent restricted to symmetric matrices.

**A badly conditioned problem.** The first attempt at this, plain gradient descent from [Theorem 1.3](#thm-1-3), diverges for any learning rate above about $0.014$, and below that it crawls. The reason is the quiet neurons. Every $s_j(t)$ is close to $-1$ most of the time, so changing all couplings $J_{ij}$ of neuron $i$ together has nearly the same effect as changing its field $h_i$, and the NLL has one direction about $N$ times steeper than the others. Gradient descent must take steps small enough for the steepest direction, and then it barely moves along the rest. The cure is to measure each input from its average, $\mu_j = \langle s_j(t) \rangle$, and write the local field as

$$
\begin{aligned}
\Theta_i(t) &= b_i + \sum_j J_{ij} \big( s_j(t) - \mu_j \big), \\
h_i &= b_i - \sum_j J_{ij} \mu_j .
\end{aligned}
$$

This is the same model with the same optimum, only described in different coordinates, and in these **centred** coordinates the steep direction is gone. A learning rate of 1 is now stable, and a few hundred iterations are enough ([`src/statlearn/learn.py`](https://github.com/songofphysics/MLab/blob/main/statistical_learning/src/statlearn/learn.py)).

```python
def glauber_learn(S0, S1, *, eta, iterations, symmetric=False, self_coupling=False, center=True,
                  init="zero",
                  # ... (starting parameters and options for monitoring)
                  ):
    N = S0.shape[1]
    # ... (starting parameters h, J)
    mu = S0.mean(0) if center else torch.zeros(N, device=dev, dtype=dt)
    X = S0 - mu  # centred inputs (equal to S0 if center=False)
    b = h + J @ mu
    M = S0.shape[0]

    for it in range(1, iterations + 1):
        theta = b + X @ J.T
        r = S1 - torch.tanh(theta)  # prediction errors, (M, N)
        gb = -r.mean(0)
        gJ = -(r.T @ X) / M
        if symmetric:
            gJ = 0.5 * (gJ + gJ.T)
        if not self_coupling:
            gJ.fill_diagonal_(0.0)
        b = b - eta * gb
        J = J - eta * gJ
        # ... (record the NLL on the training and test data)

    return LearnResult(b - J @ mu, J, history, time.perf_counter() - t0)
```

The script [`scripts/salamander_glauber.py`](https://github.com/songofphysics/MLab/blob/main/statistical_learning/scripts/salamander_glauber.py) fits the four models with $\eta = 1$ for 1,000 iterations, starting from independent neurons, and records the NLL on the test transitions as it goes. For independent neurons the optimum is known in closed form, $h_i = \operatorname{artanh} \langle s_i(t+1) \rangle$.

```python
spins = data.load_spins(device=dev, dtype=dt)
tr, te = data.train_test_split(spins)
A0, A1 = data.as_transitions(tr)
B0, B1 = data.as_transitions(te)

MODELS = [  # name, symmetric, self coupling
    ("symmetric", True, False),
    ("asymmetric", False, False),
    ("asym. + self", False, True),
]

h_ind = torch.atanh(A1.mean(0))
for name, sym, selfc in MODELS:
    results[name] = learn.glauber_learn(A0, A1, eta=args.eta, iterations=args.iterations, symmetric=sym,
                                        self_coupling=selfc, init="independent", record_every=10, test=(B0, B1))
```

These are the NLLs per time step that come out of it.

| model                       | training | test    |
| --------------------------- | -------- | ------- |
| independent neurons         | $22.77$  | $23.14$ |
| symmetric couplings         | $16.67$  | $17.19$ |
| asymmetric couplings        | $16.24$  | $16.89$ |
| asymmetric + self-couplings | $15.90$  | $16.54$ |

So the answer to our question from the introduction is yes, direction matters. Asymmetric couplings describe unseen data better than symmetric ones, by $0.30$ nats per time step, even though they have almost twice as many parameters and therefore more room to overfit. Letting each neuron remember its own last state helps by another $0.35$ nats. The test NLL is lowest after about 300 iterations and then creeps up very slightly, a sign of mild overfitting with this many couplings, but the ranking of the models never changes.

Two tests of the dynamics follow. **One step ahead**, we give the model the recorded state $s(t)$ and let it predict the next one. Its prediction for the delayed correlation is

$$\big\langle \delta s_i(t+1)\, \delta s_j(t) \big\rangle_{\text{model}} = \big\langle \delta \tanh \Theta_i(t)\, \delta s_j(t) \big\rangle_{D},$$

which we compare with the measured delayed correlations of the test data. **Free running**, we start the model from the first recorded state of each test showing and let it run for the whole movie on its own, then compare the fraction of active neurons with the recording.

```python
pred[name] = stats.connected_lagged(B0, torch.tanh(r.h + B0 @ r.J.T))[off]

s = te[:, 0, :].clone()
for t_ in range(te.shape[1]):
    act[t_] = ((s + 1) / 2).mean()
    s = mcmc.glauber_step(s, r.h, r.J, generator=gen)
```

{% include figure.liquid path="assets/img/projects/statistical_learning/salamander_glauber.png" class="img-fluid" zoomable=true caption="Kinetic Ising models of the retina, fitted to 141,848 transitions of the training half by gradient descent in centred coordinates ($\eta = 1$). (a) The NLL per time step during learning, on the test data (solid) and the training data (dotted). Independent neurons reach 23.1 on the test data, off the scale. (b) The delayed correlations $\langle \delta s_i(t+1)\, \delta s_j(t) \rangle$ of all pairs $i \ne j$ in the test data, against those predicted one step ahead from the recorded states. (c) The fraction of active neurons in the recording, averaged over the 148 test showings, against the models running freely from the first recorded state of each showing (200 runs per model)." %}

One step ahead the models are excellent. The delayed correlations come out with $r = 0.982$ for symmetric couplings and $r = 0.992$ for asymmetric ones, against a noise level of $0.987$, so the asymmetric model even beats the other half of the data. The model is given the actual recorded state at every step, so it can borrow the stimulus's effect on that state, and this is a test of how neurons influence each other from one bin to the next, which the asymmetric couplings capture very well.

Left to run freely, though, the models tell a different story. The recording swings between almost silence and bursts in which 15% of the neurons fire, always at the same moments of the movie, while the models quickly settle at a steady 1.6 to 2.2% of neurons active and stay close to it for the rest of the movie.

<span id="rem-1-2"></span>**Remark 1.2.** This failure is not a bug in the learning but a limit of the model. The retina is driven by the movie, and the bursts in panel (c) are its response to particular scenes, the same in every showing. Our models have constant fields, so they know about the network but nothing about the stimulus, and the only activity they can produce on their own is a steady state. Asked to predict one step ahead, they borrow the stimulus's effect from the recorded state, which is why they do so well there. To follow the movie, the fields would have to depend on time, $h_i(t)$, learned from the repeated showings, which is exactly what the 297 repeats of the same movie make possible<d-cite key="roudi2011mean,nguyen2017inverse"></d-cite>.

---

## Running It on a GPU

Every function in the package takes its tensors from the caller and never moves them, so where a calculation runs is decided once, at the top of each script. All scripts take `--device cpu`, `gpu` or `auto`, and the automatic choice uses the GPU only when one is available and a step is big enough to pay for it ([`src/statlearn/device.py`](https://github.com/songofphysics/MLab/blob/main/statistical_learning/src/statlearn/device.py)).

```python
GPU_MIN_WORK = 2**18

def select_device(choice="auto", work=None):
    choice = choice.lower()
    if choice == "cpu":
        return torch.device("cpu")
    if choice in ("gpu", "cuda"):
        # ... (a clear error if PyTorch sees no usable GPU)
        return torch.device("cuda")
    # ... (any other value is an error)
    if gpu_available() and (work is None or work >= GPU_MIN_WORK):
        return torch.device("cuda")
    return torch.device("cpu")

def make_generator(seed, device):
    g = torch.Generator(device=device)
    g.manual_seed(seed)
    return g
```

The random numbers come from a seeded generator that lives on the same device as the spins, so they never have to cross between CPU and GPU. The two devices use different generators, so the same seed gives statistically equivalent but not identical runs. The salamander scripts run in single precision (float32) on either device, which consumer GPUs handle many times faster than double precision and which is plenty for averages that carry a Monte Carlo error of $10^{-3}$ anyway. The five-spin scripts compare against exact results, so on the CPU they use double precision.

The benchmark ([`scripts/benchmark.py`](https://github.com/songofphysics/MLab/blob/main/statistical_learning/scripts/benchmark.py)) times the three expensive operations on a laptop with an Intel Core i5-8300H (4 cores) and an NVIDIA GeForce GTX 1050 with 4 GB of memory.

| task                        | size                | CPU     | GPU     |
| --------------------------- | ------------------- | ------- | ------- |
| Metropolis sweep, 160 spins | 100 chains          | 44.9 ms | 89.8 ms |
| Metropolis sweep, 160 spins | 1,000 chains        | 77.0 ms | 100 ms  |
| Metropolis sweep, 160 spins | 10,000 chains       | 589 ms  | 88.3 ms |
| Metropolis sweep, 160 spins | 100,000 chains      | 6.72 s  | 720 ms  |
| Glauber gradient            | 141,848 transitions | 135 ms  | 21.4 ms |
| connected triplets          | 141,997 samples     | 8.33 s  | 1.97 s  |

A Metropolis sweep is 160 small steps one after another, and on the GPU each step costs about the same however many chains it updates, because the time goes into launching the operations rather than doing the arithmetic. So up to a few thousand chains a GPU sweep takes about 90 ms whatever its size, and the CPU wins. From about 2,000 chains on the GPU pulls ahead, and at 100,000 chains it is nine times faster. The large dense operations, the Glauber gradient and the triplets, are one or a few big matrix products, which is what GPUs are built for, and they run four to six times faster. That is where the threshold of $2^{18}$ spin updates per step comes from, about 1,600 chains of 160 spins. The five-spin scripts run on the CPU, and the two salamander scripts on the GPU.

To run everything yourself, see the [README](https://github.com/songofphysics/MLab/tree/main/statistical_learning). `bash setup.sh` installs Python and the packages, `bash run.sh test` runs the tests, and `bash run.sh figures` makes every figure on this page.

---

## Final Remarks

We started by turning statistical physics around, inferring a model from its samples instead of computing samples from a model. For the Ising model this inverse problem has a friendly shape. Maximum entropy explains why fields and pairwise couplings are the natural first model, the likelihood depends on the data only through magnetisations and pair correlations, and it is convex, so learning means matching averages and can't get stuck. The hard part is computing the model's averages, and persistent Monte Carlo chains, running by the thousand in parallel, made that cheap enough for 160 neurons. Kinetic models turned out to be easier still, with an exact likelihood and no sampling at all, as long as we measured each neuron's input from its mean.

On the retina, pairwise models reproduce the firing rates and pair correlations of unseen data almost to the noise level, predict most of the three-neuron structure without being told about it, and cut the uncertainty about a hidden neuron by more than a quarter. Directed couplings describe the dynamics better than symmetric ones, and they predict the next time step almost perfectly. What none of these models can do is follow the movie, because they know about the network and not about the world it is looking at. So how much of what a neuron does is its neighbours, and how much is the scene in front of the eye?

---

## Further Reading

These are good places to go deeper into inverse problems and the physics of this page.

- H. Chau Nguyen, Riccardo Zecchina and Johannes Berg, "Inverse statistical problems, from the inverse Ising problem to data science"<d-cite key="nguyen2017inverse"></d-cite>. A long and readable review of everything on this page and much more, from Boltzmann learning and the pseudo-likelihood to mean-field shortcuts and applications to proteins and neurons. It is [free on arXiv](https://arxiv.org/abs/1702.01522).
- Elad Schneidman, Michael J. Berry II, Ronen Segev and William Bialek, "Weak pairwise correlations imply strongly correlated network states in a neural population"<d-cite key="schneidman2006weak"></d-cite>. The paper that first described a retina with a maximum-entropy Ising model and found that weak pairwise couplings add up to strong collective effects.
- Gašper Tkačik, Olivier Marre, Dario Amodei, Elad Schneidman, William Bialek and Michael J. Berry II, "Searching for collective behavior in a large network of sensory neurons"<d-cite key="tkacik2014searching"></d-cite>. The study behind the data on this page, which goes from pairwise models to models with higher-order structure and asks what the retina's collective states mean.
- David H. Ackley, Geoffrey E. Hinton and Terrence J. Sejnowski, "A learning algorithm for Boltzmann machines"<d-cite key="ackley1985learning"></d-cite>. Where the learning rule of [Definition 1.4](#def-1-4) comes from, written for networks with hidden units and still a good read.
- Roy J. Glauber, "Time-dependent statistics of the Ising model"<d-cite key="glauber1963time"></d-cite>. The paper that gave the Ising model its dynamics, solved exactly for a chain of spins.
- Yasser Roudi and John Hertz, "Mean field theory for nonequilibrium network reconstruction"<d-cite key="roudi2011mean"></d-cite>. A fast approximate way to infer the couplings of a kinetic Ising model, and a good entry point to the literature on inferring networks from spike trains. It is [free on arXiv](https://arxiv.org/abs/1009.5946).
- Erik Aurell and Magnus Ekeberg, "Inverse Ising inference using all the data"<d-cite key="aurell2012inverse"></d-cite>. Shows how to learn couplings by maximising the pseudo-likelihood of [Definition 1.6](#def-1-6) directly, with no sampling at all. It is [free on arXiv](https://arxiv.org/abs/1107.3536).
- Tijmen Tieleman, "Training restricted Boltzmann machines using approximations to the likelihood gradient"<d-cite key="tieleman2008training"></d-cite>. The short paper that introduced persistent chains for Boltzmann learning.
- David J. C. MacKay, _Information Theory, Inference, and Learning Algorithms_<d-cite key="mackay2003information"></d-cite>. A wonderful textbook whose chapters on Monte Carlo methods, Ising models and Boltzmann machines cover this page from the side of inference. It is [free online](https://www.inference.org.uk/itila/book.html).
