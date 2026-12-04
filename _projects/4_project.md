---
layout: distill
title: Quantum Circuit Emulator
description: Simulating qubits, confinement and mesons on a GPU
img: assets/img/projects/quantum_emulator/quench_correlations.png
importance: 4
category: work
related_publications: false
giscus_comments: false
date: 2023-11-25

authors:
  - name: Sangeet. S
    url: "https://songofphysics.github.io/bio/"
    affiliations:
      name: University of Cologne

bibliography: 4_project.bib

toc:
  - name: Qubits and Circuits
  - name: Gates Without Big Matrices
  - name: The Ising Chain as a Circuit
  - name: How Small Must the Time Step Be?
  - name: After the Quench
  - name: Entanglement
  - name: Mesons Made of Domain Walls
  - name: Measuring Like a Quantum Computer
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

In 1981 Richard Feynman gave a talk with a simple complaint. A computer that follows the rules of classical physics struggles to simulate quantum physics, because the description of a quantum system grows exponentially with its size. Twenty spins need about a million complex numbers. Forty spins need about a trillion. His way out was to build the computer out of quantum parts instead, and he ended the written version with a line that is quoted to this day<d-cite key="feynman1982simulating"></d-cite>.

> Nature isn't classical, dammit, and if you want to make a simulation of nature, you'd better make it quantum mechanical, and by golly it's a wonderful problem, because it doesn't look so easy.

Fifteen years later Seth Lloyd showed that the idea works. A quantum computer can follow the time evolution of any system with local interactions, by chopping the evolution into short steps and building each step out of simple operations on one or two qubits<d-cite key="lloyd1996universal"></d-cite>. That recipe is called **digital quantum simulation**, and it is what this page is about.

We will do it backwards. Before anybody hands us a quantum computer, we can _emulate_ one on an ordinary computer, as long as we keep the number of qubits small. That is useful for testing quantum algorithms, and it is also a fine way to learn quantum many-body physics, because an emulator lets us look at things a real device never shows us, such as the full state and its entanglement. The physics we will chase is **confinement**. In particle physics, quarks are never seen alone because the force between them does not weaken with distance. They are always bound into mesons and baryons. Kormos, Collura, Takács and Calabrese showed that the same thing happens in a humble chain of quantum spins<d-cite key="kormos2017realtime"></d-cite>, and Vovrosh and Knolle later watched it happen on a real IBM quantum computer<d-cite key="vovrosh2021confinement"></d-cite>.

The emulator is a small [Julia](https://julialang.org/) package that runs on a CPU or on an NVIDIA GPU<d-cite key="srinivasan2026quantumemulator"></d-cite>, and every figure on this page comes from it. The way the circuit is built follows Markus Schmitt's notes on quantum circuits<d-cite key="schmittquantumcircuits"></d-cite>. Code excerpts appear wherever the idea behind them has just been explained, and each one links to the full file on GitHub.

---

## Qubits and Circuits

A classical bit is either 0 or 1. A **qubit** is a quantum system with two basis states, written $\lvert 0 \rangle$ and $\lvert 1 \rangle$, and its general state is a superposition

$$a \lvert 0 \rangle + b \lvert 1 \rangle, \qquad \lvert a \rvert^2 + \lvert b \rvert^2 = 1,$$

with complex amplitudes $a$ and $b$. With $L$ qubits there is one basis state for every string of $L$ bits, so $2^L$ of them in total.

<div class="box-definition" markdown="1" id="def-1-1">

**Definition 1.1.** A **register** of $L$ qubits is a state

$$\psi = \sum_{n=0}^{2^L - 1} \psi_n \lvert n \rangle, \qquad \sum_{n} \lvert \psi_n \rvert^2 = 1,$$

where the basis state $\lvert n \rangle$ has the bits of the integer $n$ as its qubit values. **Qubit $i$ is bit $i - 1$ of $n$**, so qubit 1 is the least significant bit. Each qubit is also a spin, with the **Pauli operators**

$$\begin{gathered} X = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}, \qquad Y = \begin{pmatrix} 0 & -i \\ i & 0 \end{pmatrix}, \\ Z = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix} \end{gathered}$$

in the basis $\lvert 0 \rangle, \lvert 1 \rangle$. We write $X_i, Y_i, Z_i$ for the operator acting on qubit $i$ alone. Then

$$Z_i \lvert n \rangle = (1 - 2 b_i) \lvert n \rangle,$$

where $b_i$ is the value of qubit $i$ in $n$.

</div>

In words, the state of the register is a list of $2^L$ complex numbers, one for each bit string. The bit $b_i = 0$ means that spin $i$ points up ($Z_i = +1$) and $b_i = 1$ means that it points down ($Z_i = -1$).

<span id="eg-1-1"></span>**Example 1.1.** Take $L = 3$ and $n = 5$, which is $101$ in binary. Reading from the right, qubit 1 is 1, qubit 2 is 0 and qubit 3 is 1. So $\lvert 5 \rangle$ has spins 1 and 3 pointing down and spin 2 pointing up, and $Z_1 \lvert 5 \rangle = -\lvert 5 \rangle$, $Z_2 \lvert 5 \rangle = +\lvert 5 \rangle$. Many textbooks write the bits the other way round, with qubit 1 on the left<d-cite key="nielsen2010quantum"></d-cite>. No physical result depends on the order, but code that mixes the two orders will happily produce nonsense, so it pays to pick one and stick to it.

The list of amplitudes is also why emulation gets expensive. Stored as two 8-byte numbers each, $2^L$ amplitudes take $16 \cdot 2^L$ bytes. That is 16 MB for $L = 20$ and 16 GB for $L = 30$. Every extra qubit doubles the bill, which was exactly Feynman's point.

A quantum computer changes the state with **gates**, which are unitary operators acting on one or two qubits at a time. The ones we need are rotations.

<div class="box-definition" markdown="1" id="def-1-2">

**Definition 1.2.** For an angle $\theta$, the **rotation gates** are

$$R_x(\theta) := e^{-i\theta X/2} = \begin{pmatrix} \cos\frac{\theta}{2} & -i\sin\frac{\theta}{2} \\ -i\sin\frac{\theta}{2} & \cos\frac{\theta}{2} \end{pmatrix},$$

$$R_z(\theta) := e^{-i\theta Z/2} = \begin{pmatrix} e^{-i\theta/2} & 0 \\ 0 & e^{i\theta/2} \end{pmatrix},$$

acting on one qubit, and the two-qubit gate

$$\begin{aligned} R_{zz}(\theta) &:= e^{-i\theta Z \otimes Z/2} \\ &= \mathrm{diag}\big(e^{-i\theta/2},\ e^{i\theta/2},\ e^{i\theta/2},\ e^{-i\theta/2}\big) \end{aligned}$$

in the basis $\lvert 00 \rangle, \lvert 01 \rangle, \lvert 10 \rangle, \lvert 11 \rangle$. A **circuit** is a sequence of gates.

</div>

The matrix forms follow from $X^2 = Z^2 = 1$, which turns the exponential series into

$$e^{-i\theta X/2} = \cos\frac{\theta}{2} - i \sin\frac{\theta}{2}\, X,$$

and the same for $Z$. In the code each gate is a small matrix ([`src/gates.jl`](https://github.com/songofphysics/MLab/blob/main/quantum_emulator/src/gates.jl)).

```julia
rx(θ::Real) = ComplexF64[cos(θ / 2) -im*sin(θ / 2); -im*sin(θ / 2) cos(θ / 2)]
rz(θ::Real) = ComplexF64[cis(-θ / 2) 0; 0 cis(θ / 2)]
rzz(θ::Real) = ComplexF64[cis(-θ / 2) 0 0 0; 0 cis(θ / 2) 0 0; 0 0 cis(θ / 2) 0; 0 0 0 cis(-θ / 2)]
```

At the end of a circuit we **measure** every qubit. The outcome is one bit string $n$, drawn with the Born probability $P(n) = \lvert \psi_n \rvert^2$, and the state is gone. We will come back to what that means for an experiment in the [section on measurement](#measuring-like-a-quantum-computer).

---

## Gates Without Big Matrices

A gate $U$ on qubit $q$ is, as an operator on the whole register, the tensor product

$$U_q := 1 \otimes \cdots \otimes U \otimes \cdots \otimes 1,$$

with $U$ in the slot of qubit $q$. Written out, that is a $2^L \times 2^L$ matrix. Even stored as a sparse matrix it has $2^{L+1}$ nonzero entries and has to be rebuilt for every gate and every angle. There is a much better way, because the gate touches the amplitudes in pairs.

<div class="box-theorem" markdown="1" id="thm-1-1">

**Theorem 1.1 (pair update).** Let $U = (U_{ab})_{a, b \in \lbrace 0, 1 \rbrace}$ act on qubit $q$ of the register $\psi$, and let $\psi^\prime = U_q \psi$. For every $n_0$ whose bit $q - 1$ is 0, put $n_1 := n_0 + 2^{q-1}$. Then

$$\begin{aligned} \psi'_{n_0} &= U_{00}\, \psi_{n_0} + U_{01}\, \psi_{n_1}, \\ \psi'_{n_1} &= U_{10}\, \psi_{n_0} + U_{11}\, \psi_{n_1}. \end{aligned}$$

Every amplitude belongs to exactly one such pair, so applying a gate costs $O(2^L)$ operations and no extra memory.

</div>

{% details Proof %}

Write $m_q$ for the value of qubit $q$ in the bit string $m$. The operator $U_q$ acts on qubit $q$ only, so for basis states

$$\langle m \vert U_q \vert n \rangle = \begin{cases} U_{m_q n_q} & \text{if } m_i = n_i \text{ for all } i \neq q, \\ 0 & \text{otherwise.} \end{cases}$$

Hence

$$\psi'_m = \sum_n \langle m \vert U_q \vert n \rangle\, \psi_n = \sum_{b \in \lbrace 0, 1 \rbrace} U_{m_q b}\, \psi_{m[q \to b]},$$

where $m[q \to b]$ is $m$ with qubit $q$ set to $b$. Qubit $q$ is bit $q - 1$, so setting it to 0 or 1 turns $m$ into $n_0$ or $n_0 + 2^{q-1} = n_1$, where $n_0$ is $m$ with that bit cleared. Taking $m = n_0$ (so $m_q = 0$) gives the first formula and $m = n_1$ (so $m_q = 1$) gives the second. Finally, the map $m \mapsto (n_0, m_q)$ is a bijection from $\lbrace 0, \dots, 2^L - 1 \rbrace$ to the $2^{L-1}$ values of $n_0$ times $\lbrace 0, 1 \rbrace$, so the pairs cover every amplitude exactly once. Each pair costs a fixed number of operations, and there are $2^{L-1}$ pairs.

{% enddetails %}

The pairs are independent of each other, which is perfect for a GPU. We launch one thread per pair, and thread $k$ needs to find its $n_0$. That is the number $k$ with a zero bit squeezed in at position $q - 1$, and two bit shifts do it.

<span id="eg-1-2"></span>**Example 1.2.** Take $L = 3$ and $q = 2$, so the zero goes into bit 1. The thread indices $k = 0, 1, 2, 3$ are $00, 01, 10, 11$ in binary, and squeezing in a zero gives $000, 001, 100, 101$, so $n_0 = 0, 1, 4, 5$. Adding $2^{q-1} = 2$ gives $n_1 = 2, 3, 6, 7$. Every number from 0 to 7 appears once, and each pair differs exactly in qubit 2.

Here is the kernel, written with [KernelAbstractions.jl](https://github.com/JuliaGPU/KernelAbstractions.jl) so that the same code runs on the CPU and the GPU. The register is a matrix with one state per column, so a single launch can update a whole batch of states, for example one per field value. The gate array `U` holds either one gate for all columns or one gate per column.

```julia
# Insert a zero bit at position p (0-based) into the integer m.
@inline insert_zero(m, p) = ((m >> p) << (p + 1)) | (m & ((one(m) << p) - one(m)))

@kernel function _apply_1q_kernel!(ψ, @Const(U), q0)
    k, c = @index(Global, NTuple)          # pair k of column c
    g = size(U, 3) == 1 ? 1 : c            # one gate for all columns, or one per column
    n0 = insert_zero(k - 1, q0)
    n1 = n0 | (1 << q0)
    @inbounds begin
        a0 = ψ[n0 + 1, c]
        a1 = ψ[n1 + 1, c]
        ψ[n0 + 1, c] = U[1, 1, g] * a0 + U[1, 2, g] * a1
        ψ[n1 + 1, c] = U[2, 1, g] * a0 + U[2, 2, g] * a1
    end
end
```

The `+ 1` is there because Julia counts array positions from 1. A two-qubit gate works the same way on groups of four amplitudes that differ only in the two qubits, with two zeros squeezed in instead of one.

---

## The Ising Chain as a Circuit

Now we need something to simulate. The **quantum Ising chain** is the workhorse of quantum many-body physics. It is a ring of spins that like to point the same way as their neighbours, sitting in a magnetic field.

<div class="box-definition" markdown="1" id="def-1-3">

**Definition 1.3.** The **quantum Ising chain** of $L$ spins on a ring has the Hamiltonian

$$H = -J \sum_{i=1}^{L} Z_i Z_{i+1} - h_z \sum_{i=1}^{L} Z_i - h_x \sum_{i=1}^{L} X_i,$$

where $Z_{L+1} := Z_1$ closes the ring, with **coupling** $J \gt 0$, **longitudinal field** $h_z$ and **transverse field** $h_x$. We set $J = 1$, so energies are in units of $J$ and times in units of $1/J$.

</div>

Each term has a clear job. The first one lowers the energy by $J$ for every pair of neighbours that agree and raises it by $J$ for every pair that disagree. The second one favours spins pointing up along the Ising axis $z$, hence "longitudinal". The third one does not care about up or down at all. It flips spins, and it is what makes the chain quantum, because without it every basis state $\lvert n \rangle$ would simply be an eigenstate.<d-footnote>Kormos et al. write the same model with the Ising axis along $x$, so their longitudinal field multiplies $\sigma^x$ and is called $h_x$, and their transverse field is $h_z$. The physics is identical. Only the letters swap, which is exactly the kind of convention that makes reading two papers side by side a small adventure.</d-footnote>

A boundary between an up region and a down region is called a **domain wall**, or a **kink**. With $h_x = 0$ the energy of a basis state only depends on how many kinks it has and how many spins point down. So the cheapest way to disturb the all-up state is to flip a block of $\ell$ neighbouring spins. That creates two kinks, which cost $2J$ each, and $\ell$ spins against the field, which cost $2h_z$ each.

$$E_{\text{block}} - E_{\text{all up}} = 4J + 2 h_z \ell.$$

Keep an eye on this formula. When $h_z = 0$ the two kinks can drift apart for free. When $h_z \gt 0$ the energy grows linearly with their distance, like a string pulling them together. This is the seed of [confinement](#mesons-made-of-domain-walls).

To evolve a state in time we need $e^{-iHt}\psi$. The trouble is that $H$ has two parts that do not commute. Call them

$$\begin{aligned} A &:= -J \sum_i Z_i Z_{i+1} - h_z \sum_i Z_i, \\ B &:= -h_x \sum_i X_i. \end{aligned}$$

$A$ is diagonal in our basis and $B$ is a sum of single-qubit terms, so each of $e^{-i\tau A}$ and $e^{-i\tau B}$ is easy on its own. Their product is not $e^{-i\tau H}$, but for a short time step it comes close.

<div class="box-definition" markdown="1" id="def-1-4">

**Definition 1.4.** The **second-order Trotter step** with time step $\Delta t$ is

$$S(\Delta t) := e^{-i\Delta t B/2}\, e^{-i\Delta t A}\, e^{-i\Delta t B/2},$$

and the state at time $t = N \Delta t$ is approximated by $S(\Delta t)^N \psi(0)$.

</div>

Every factor is a layer of gates from [Definition 1.2](#def-1-2). The terms of $B$ act on different qubits and commute, and so do the terms of $A$, so the exponentials split into products.

$$\begin{aligned} e^{-i\Delta t B/2} &= \prod_{i=1}^{L} R_x^{(i)}(-h_x \Delta t), \\ e^{-i\Delta t A} &= \prod_{i=1}^{L} R_{zz}^{(i, i+1)}(-2J\Delta t) \prod_{i=1}^{L} R_z^{(i)}(-2 h_z \Delta t). \end{aligned}$$

For example, the transverse field on one qubit gives

$$e^{-i(\Delta t/2)(-h_x X)} = e^{-i(-h_x\Delta t) X/2} = R_x(-h_x\Delta t).$$

One Trotter step is therefore a circuit with $L$ two-qubit gates and $3L$ single-qubit gates, which is exactly what a quantum computer would run. How good is the approximation?

<div class="box-theorem" markdown="1" id="thm-1-2">

**Theorem 1.2 (Trotter error).** For every $N$ and $t = N\Delta t$,

$$\left\lVert S(\Delta t)^N - e^{-iHt} \right\rVert \le \frac{(\lVert A \rVert + \lVert B \rVert)^3}{3}\, t\, \Delta t^2,$$

where $\lVert \cdot \rVert$ is the operator norm. The error of the evolved state at a fixed time is $O(\Delta t^2)$.

</div>

{% details Proof %}

We first compare one step with the exact step and then add up the errors. Let $E(s) := e^{-isH}$ and $D(s) := S(s) - E(s)$ for real $s$. Both $S$ and $E$ are products of exponentials of fixed matrices, so they are infinitely differentiable in $s$.

**One step.** Write $S = fgf$ with $f(s) = e^{-isB/2}$ and $g(s) = e^{-isA}$. Then

$$\begin{aligned} f' &= -\tfrac{i}{2}Bf, & f'' &= -\tfrac{1}{4}B^2 f, \\ g' &= -iAg, & g'' &= -A^2 g, \end{aligned}$$

and at $s = 0$ all exponentials are the identity. By the product rule,

$$S'(0) = -\tfrac{i}{2}B - iA - \tfrac{i}{2}B = -iH = E'(0),$$

$$\begin{aligned} S''(0) &= f''(0) + g''(0) + f''(0) \\ &\quad + 2f'(0)g'(0) + 2f'(0)f'(0) \\ &\quad + 2g'(0)f'(0) \\ &= -\tfrac{1}{2}B^2 - A^2 - BA - \tfrac{1}{2}B^2 - AB \\ &= -(A + B)^2 = E''(0). \end{aligned}$$

So $D$ and its first two derivatives vanish at $0$, and Taylor's theorem with integral remainder (which holds for matrix-valued functions entry by entry) gives

$$D(\Delta t) = \int_0^{\Delta t} \frac{(\Delta t - s)^2}{2}\, D'''(s)\, ds,$$

and therefore

$$\lVert D(\Delta t) \rVert \le \frac{\Delta t^3}{6} \sup_{0 \le s \le \Delta t} \lVert D'''(s) \rVert.$$

The third derivative of $fgf$ is a sum of products $f^{(a)} g^{(b)} f^{(c)}$ with $a + b + c = 3$ and multinomial weights $3!/(a!\,b!\,c!)$. Each factor is a power of $-iB/2$ or $-iA$ times a unitary, so $\lVert f^{(a)} \rVert = (\lVert B \rVert/2)^a$ and $\lVert g^{(b)} \rVert = \lVert A \rVert^b$. By the multinomial theorem, and because $E^{\prime\prime\prime} = (-iH)^3 E$,

$$\begin{aligned} \lVert S''' \rVert &\le \left(\frac{\lVert B \rVert}{2} + \lVert A \rVert + \frac{\lVert B \rVert}{2}\right)^3 \\ &= (\lVert A \rVert + \lVert B \rVert)^3, \\ \lVert E''' \rVert &= \lVert H \rVert^3 \le (\lVert A \rVert + \lVert B \rVert)^3. \end{aligned}$$

Therefore

$$\lVert S(\Delta t) - E(\Delta t) \rVert \le \frac{(\lVert A \rVert + \lVert B \rVert)^3}{3}\, \Delta t^3.$$

**Many steps.** With $S = S(\Delta t)$ and $E = E(\Delta t)$, the telescoping identity

$$S^N - E^N = \sum_{k=0}^{N-1} S^{k}\, (S - E)\, E^{N-1-k}$$

can be checked by expanding, since neighbouring terms cancel. $S$ and $E$ are unitary, so every term has norm at most $\lVert S - E \rVert$, and

$$\lVert S^N - E^N \rVert \le N\, \lVert S - E \rVert.$$

Inserting the one-step bound and $N = t/\Delta t$ proves the theorem. For a normalised state the error of the state is at most this operator norm, and an expectation value of an observable $O$ moves by at most $2\lVert O \rVert$ times it.

{% enddetails %}

The constant in the theorem grows like $L^3$, so the bound is far too pessimistic for a long chain.<d-footnote>Sharper bounds replace the norms by norms of commutators such as $[A, [A, B]]$, which only see neighbouring spins. They show that the error per spin does not grow with $L$.</d-footnote> What we should take away is the power of $\Delta t$. Halving the time step should cut the error by a factor of four, and we will check that in the [next section](#how-small-must-the-time-step-be).

There is a shortcut for the middle layer. Since $A$ is diagonal, $e^{-i\Delta t A}$ just multiplies each amplitude $\psi_n$ by the phase $e^{-i\Delta t E_n}$, where $E_n := \langle n \vert A \vert n \rangle$. And $E_n$ only needs two bit counts. The number of down spins is the number of 1 bits in $n$. A kink sits wherever neighbouring bits differ, which is exactly where $n$ and its cyclic shift by one position, $\mathrm{rot}(n)$, differ. So

$$\begin{aligned} \sum_i Z_i &= L - 2\,\mathrm{popcount}(n), \\ \sum_i Z_i Z_{i+1} &= L - 2\,\mathrm{popcount}\big(n \oplus \mathrm{rot}(n)\big), \end{aligned}$$

where $\mathrm{popcount}$ counts the 1 bits and $\oplus$ is the bitwise exclusive or.

<span id="eg-1-3"></span>**Example 1.3.** Take $L = 4$ and $n = 1$, which is the all-up state with qubit 1 flipped. Then $\mathrm{popcount}(n) = 1$, so $\sum_i Z_i = 2$. The bits are $0001$ and their cyclic shift is $1000$, which differ in two places, so there are two kinks and $\sum_i Z_i Z_{i+1} = 0$. Hence $E_1 = -2h_z$. The all-up state has $E_0 = -4J - 4h_z$, so the flip costs $4J + 2h_z$, which matches the block formula above with $\ell = 1$.

The code computes $E_n$ inside the kernel and applies the phase, so one pass over the register replaces $2L$ gate applications ([`src/ising.jl`](https://github.com/songofphysics/MLab/blob/main/quantum_emulator/src/ising.jl)).

```julia
@inline function diag_energy(n, L, J::T, hz::T, periodic::Bool) where {T}
    sz = L - 2 * count_ones(n)                          # Σ Z_i
    if periodic
        rot = (n >> 1) | ((n & 1) << (L - 1))           # cyclic shift by one qubit
        szz = L - 2 * count_ones(n ⊻ rot)               # Σ Z_i Z_{i+1}
    else
        szz = (L - 1) - 2 * count_ones((n ⊻ (n >> 1)) & ((1 << (L - 1)) - 1))
    end
    return -J * T(szz) - hz * T(sz)
end

@kernel function _diag_phase_kernel!(ψ, @Const(J), @Const(hz), τ, L, periodic)
    k, c = @index(Global, NTuple)
    @inbounds ψ[k, c] *= cis(-τ * diag_energy(k - 1, L, J[c], hz[c], periodic))
end
```

One more saving. The closing half-layer $e^{-i\Delta t B/2}$ of one step is immediately followed by the opening half-layer of the next one, and the two merge into a single layer $e^{-i\Delta t B}$. So $N$ steps need $N + 1$ layers of $R_x$ gates instead of $2N$.

```julia
function evolve!(ψ::AbstractMatrix, st::TrotterStepper, nsteps::Integer)
    nsteps <= 0 && return ψ
    lowprec = real(eltype(ψ)) !== Float64
    n0 = lowprec ? _norm2(ψ) : Float64[]
    _apply_x_layer!(ψ, st.xhalf)                       # R_x(-h_x Δt) on every qubit
    for s in 1:nsteps
        _apply_a_layer!(ψ, st)                         # the diagonal phase
        _apply_x_layer!(ψ, s == nsteps ? st.xhalf : st.xfull)
    end
    lowprec && _renormalise!(ψ, n0)                    # see the GPU section
    return ψ
end
```

The package also keeps the literal circuit, gate by gate, and the tests check that both give the same state to rounding error. The figure shows what the shortcut buys.

{% include figure.liquid path="assets/img/projects/quantum_emulator/trotter_timing_cpu.png" class="img-fluid" zoomable=true caption="Time for one Trotter step of a single state on the CPU (4 threads, Float64), for $L = 4$ to $22$ qubits. Squares apply the circuit gate by gate, circles use the fused diagonal layer. The dashed line is proportional to $L\,2^L$, the cost of $L$ gate layers of $2^L$ amplitudes each. Each point is the median of several repetitions after a warm-up run." %}

For large $L$ both versions follow $L\,2^L$, and the fused one is about twice as fast. The bumps at small $L$ come from the threading overhead and the processor's caches, not from the algorithm.

---

## How Small Must the Time Step Be?

To measure the Trotter error we need the exact answer. For a few qubits we could diagonalise $H$, but there is a neater method that only needs to multiply $H$ by a vector. We can do that without storing $H$, using the bit tricks from above for the diagonal part and bit flips for the $X_i$.

<div class="box-theorem" markdown="1" id="thm-1-3">

**Theorem 1.3 (Chebyshev expansion).** Let $R \gt 0$ with $\lVert H \rVert \le R$, and let $T_k$ be the Chebyshev polynomials, $T_0(y) = 1$, $T_1(y) = y$, $T_{k+1}(y) = 2y\,T_k(y) - T_{k-1}(y)$. Then

$$e^{-iHt} = J_0(Rt) + 2 \sum_{k=1}^{\infty} (-i)^k J_k(Rt)\, T_k(H/R),$$

where $J_k$ are the Bessel functions of the first kind.

</div>

{% details Proof %}

We use the generating function of the Bessel functions as their definition. For complex $z$ and $w \neq 0$,

$$e^{\frac{z}{2}(w - 1/w)} = \sum_{k=-\infty}^{\infty} J_k(z)\, w^k,$$

which gives

$$J_k(z) = \sum_{j \ge 0,\ j + k \ge 0} \frac{(-1)^j}{j!\,(j + k)!} \left(\frac{z}{2}\right)^{2j + k}.$$

Replacing $w$ by $-1/w$ leaves the left side unchanged, so comparing coefficients gives $J_{-k} = (-1)^k J_k$. Replacing $z$ by $-z$ and $w$ by $-w$ also leaves it unchanged, so $J_k(-z) = (-1)^k J_k(z)$.

Now put $w = i e^{i\theta}$ for real $\theta$. Then

$$\frac{1}{2}\left(w - \frac{1}{w}\right) = \frac{i}{2}\left(e^{i\theta} + e^{-i\theta}\right) = i \cos\theta,$$

and

$$\begin{aligned} e^{iz\cos\theta} &= \sum_{k} J_k(z)\, i^k e^{ik\theta} \\ &= J_0(z) + \sum_{k \ge 1} i^k J_k(z)\, e^{ik\theta} \\ &\quad + \sum_{k \ge 1} i^{-k} J_{-k}(z)\, e^{-ik\theta} \\ &= J_0(z) + 2\sum_{k\ge 1} i^k J_k(z) \cos k\theta, \end{aligned}$$

because $i^{-k} J_{-k} = i^{-k}(-1)^k J_k = i^k J_k$. With $z = -x$ and $J_k(-x) = (-1)^k J_k(x)$ this becomes

$$e^{-ix\cos\theta} = J_0(x) + 2\sum_{k \ge 1} (-i)^k J_k(x) \cos k\theta.$$

$H$ is Hermitian, so it has an orthonormal eigenbasis with real eigenvalues $\lambda$, and $\lvert \lambda \rvert \le R$. Write $\lambda = R\cos\theta$ and $x = Rt$. We have $\cos k\theta = T_k(\cos\theta)$, because both sides start with $1$ and $\cos\theta$ and obey the same recurrence, since

$$\cos(k+1)\theta + \cos(k-1)\theta = 2\cos\theta\cos k\theta.$$

So the identity above reads

$$e^{-i\lambda t} = J_0(Rt) + 2\sum_{k\ge1}(-i)^k J_k(Rt)\,T_k(\lambda/R)$$

for every eigenvalue. Both sides of the theorem act on each eigenvector as multiplication by these two equal numbers, so they are equal. The series converges in norm. Every term of the series for $J_k(x)$ is at most the corresponding term of $\frac{(x/2)^k}{k!}\, e^{x^2/4}$ written as a power series, so

$$\lvert J_k(x) \rvert \le \frac{(x/2)^k}{k!}\, e^{x^2/4},$$

while $\lVert T_k(H/R) \rVert \le 1$ since $\lvert \cos k\theta \rvert \le 1$.

{% enddetails %}

The bound in the proof shows that the coefficients $J_k(Rt)$ fall off faster than exponentially once $k$ is large enough, and in practice they become negligible soon after $k$ passes $Rt$. The code builds $T_k(H/R)\psi$ with the three-term recurrence, so it only ever holds three vectors, and it stops once $k \gt Rt$ and the Bessel coefficients have fallen below $10^{-14}$. As a bound we take

$$R = L\,(\lvert J \rvert + \lvert h_z \rvert + \lvert h_x \rvert),$$

which follows from the triangle inequality, because each of the $3L$ terms of $H$ has norm $\lvert J \rvert$, $\lvert h_z \rvert$ or $\lvert h_x \rvert$.

```julia
Tprev = copy(ψ0)                                   # T_0(H/R) ψ0
Tcur = similar(ψ0)
apply_hamiltonian!(Tcur, ψ0, ch; a=1 / R)          # T_1(H/R) ψ0
result = coeffs[1] .* Tprev .+ coeffs[2] .* Tcur
Tnext = similar(ψ0)
for k in 3:length(coeffs)
    apply_hamiltonian!(Tnext, Tcur, ch; a=2 / R)   # 2 (H/R) T_k ψ0 ...
    Tnext .-= Tprev                                #   ... minus T_{k-1} ψ0
    result .+= Complex{T}(coeffs[k]) .* Tnext
    Tprev, Tcur, Tnext = Tcur, Tnext, Tprev
end
```

Here `coeffs[k + 1]` is $(2 - \delta_{k0})(-i)^k J_k(Rt)$. Now we can compare. We start 12 spins in the all-up state $\lvert 0 \cdots 0 \rangle$, switch on $h_x = 0.5$ and follow the magnetisation

$$M(t) := \frac{1}{L}\sum_{i=1}^{L} \langle Z_i \rangle(t),$$

once with the Trotter circuit and once exactly.

{% include figure.liquid path="assets/img/projects/quantum_emulator/trotter_accuracy.png" class="img-fluid" zoomable=true caption="Trotter error of the magnetisation for $L = 12$, $h_x = 0.5$, $h_z = 0$, starting from $\lvert 0 \cdots 0 \rangle$, compared with the Chebyshev evolution. The left panel shows $\lvert M_{\text{Trotter}}(t) - M_{\text{exact}}(t) \rvert$ for five time steps. The right panel shows its maximum over $0 \le t \le 25$, with a line proportional to $\Delta t^2$ and the tolerance of $0.01$ (dotted)." %}

The maximum error is $0.16$, $0.040$, $0.0072$, $0.0018$ and $0.00046$ for $\Delta t = 0.5$, $0.25$, $0.1$, $0.05$ and $0.025$. Each halving of the step cuts it by almost exactly four, as [Theorem 1.2](#thm-1-2) promised. The largest step that keeps the error below $0.01$ is $\Delta t = 0.1$, and we use it from now on, except for the long runs of the meson section, where $\Delta t = 0.05$ keeps the error small over a much longer time.

---

## After the Quench

A **quench** is the simplest experiment in this field. We prepare the ground state of one Hamiltonian and then suddenly evolve with another. Here we start in $\lvert 0 \cdots 0 \rangle$, with every spin up, which is the ground state when $h_x = 0$ and $h_z \ge 0$. Then we switch on the transverse field $h_x$ and watch. We run two families of quenches.

- $h_z = 0$ with $h_x = 0.25, 0.5, 0.75$. The two kinks of a flipped block cost the same energy at any distance, so they are free to fly apart.
- $h_x = 0.2$ with $h_z = 0.15, 0.3, 0.45$. Now separating the kinks costs energy.

All six runs evolve together as one batch of six columns, and at every time step we measure three things from the same state. The first is $M(t)$. Since the chain and the initial state look the same from every site, $\langle Z_i \rangle$ is the same for every $i$, and averaging over $i$ only reduces rounding noise. The second is the connected correlation.

<div class="box-definition" markdown="1" id="def-1-5">

**Definition 1.5.** The **connected correlation** at distance $x$ is

$$C(x, t) := \frac{1}{L}\sum_{i=1}^{L} \Big( \langle Z_i Z_{i+x} \rangle - \langle Z_i \rangle \langle Z_{i+x} \rangle \Big),$$

with indices taken around the ring.

</div>

$C(x, t)$ asks whether knowing spin $i$ tells us anything about spin $i + x$ beyond what we already knew from the average. It is zero for a product state, where the spins are independent. On a ring $C(x) = C(L - x)$, so distances up to $L/2$ are enough.

Both $Z_i$ and $Z_i Z_{i+x}$ are diagonal, so their expectation values are sums of $\lvert \psi_n \rvert^2$ weighted by a function of the bits of $n$. And the whole sum over $i$ at distance $x$ is again a bit count,

$$\sum_i Z_i Z_{i+x} \lvert n \rangle = \big(L - 2\,\mathrm{popcount}(n \oplus \mathrm{rot}_x n)\big)\lvert n \rangle,$$

where $\mathrm{rot}_x$ shifts the bits cyclically by $x$ positions. The argument is the same as for $x = 1$ in [Example 1.3](#eg-1-3). So one pass over the register gives one distance, and no operator matrix is ever built ([`src/observables.jl`](https://github.com/songofphysics/MLab/blob/main/quantum_emulator/src/observables.jl)).

```julia
@inline _zbit(n, q) = 1 - 2 * ((n >> q) & 1)            # eigenvalue of Z on qubit q+1

@inline function _diag_value(n, kind, a, b, L)
    if kind == _OBS_Z                                    # Z_i, a = i - 1
        return _zbit(n, a)
    elseif kind == _OBS_ZZ                               # Z_i Z_j
        return _zbit(n, a) * _zbit(n, b)
    elseif kind == _OBS_ZZ_RING                          # Σ_i Z_i Z_{i+x}, a = x
        mask = (1 << L) - 1
        rot = ((n >> a) | (n << (L - a))) & mask         # cyclic shift by x
        return L - 2 * count_ones(n ⊻ rot)
    else                                                 # open chain
        m = (n ⊻ (n >> a)) & ((1 << (L - a)) - 1)
        return (L - a) - 2 * count_ones(m)
    end
end

@kernel function _weigh_kernel!(w, @Const(ψ), kind, a, b, L)
    k, c = @index(Global, NTuple)
    @inbounds w[k, c] = abs2(ψ[k, c]) * _diag_value(k - 1, kind, a, b, L)
end
```

A column sum of `w` then gives the expectation value for every state in the batch. The third quantity, the entanglement entropy, gets [its own section](#entanglement). First the magnetisation.

{% include figure.liquid path="assets/img/projects/quantum_emulator/quench_magnetisation.png" class="img-fluid" zoomable=true caption="Magnetisation $M(t)$ after the quench from $\lvert 0 \cdots 0 \rangle$, for $L = 16$ spins with $\Delta t = 0.1$. The left panel has $h_z = 0$ and three transverse fields, the right panel has $h_x = 0.2$ and three longitudinal fields. Note the very different vertical scales." %}

The two panels tell two different stories. Without a longitudinal field, the magnetisation melts. For $h_x = 0.75$ it falls from 1 to about $0.27$ within six time units. With a longitudinal field, the magnetisation hardly moves. It stays above $0.978$ and oscillates in a regular pattern, faster for larger $h_z$. The correlations show why.

{% include figure.liquid path="assets/img/projects/quantum_emulator/quench_correlations.png" class="img-fluid" zoomable=true caption="Connected correlation $C(x, t)$ for distances $1 \le x \le 8$ on a ring of $L = 16$ spins, from the same runs as the magnetisation. Top row, $h_z = 0$ with $h_x = 0.25, 0.5, 0.75$. Bottom row, $h_x = 0.2$ with $h_z = 0.15, 0.3, 0.45$. Each row has its own colour scale, symmetric about zero, and the bottom row's is more than thirty times smaller." %}

In the top row the correlations spread out from short distances to long ones in a cone. The quench creates pairs of kinks everywhere along the chain, the two kinks of a pair fly off in opposite directions, and spins that are hit by kinks from the same pair become correlated. The edge of the cone moves faster for a larger $h_x$, because $h_x$ is what lets the kinks hop. For $h_x = 0.75$ it reaches the far side of the ring, eight sites away, within about five time units.

In the bottom row nothing spreads. The correlations stay at distances of one or two sites and keep oscillating there. The kinks are created in pairs as before, but the string between them pulls them back, so they never get far.

{% details What happens on a longer chain? %}

A ring of 16 spins is small, and kinks that fly apart meet each other again on the far side after a short time. To check which features survive, the same quench was run on the GPU with $L = 20$.

{% include figure.liquid path="assets/img/projects/quantum_emulator/quench_magnetisation_L20_gpu.png" class="img-fluid" zoomable=true caption="The same quenches as above on a ring of $L = 20$ spins, computed on the GPU in single precision." %}

With confinement the two chain lengths agree to within $2 \times 10^{-6}$ in $M(t)$ up to $t = 25$, so 16 spins are already plenty. Without confinement they agree only at early times. The dips and revivals of the left panel move to later times on the longer ring, and for $h_x = 0.75$ the first revival moves from $t \approx 11$ to $t \approx 13.5$. The late-time wiggles at $h_z = 0$ are therefore an echo of the ring's finite size, not a property of the infinite chain.

{% enddetails %}

---

## Entanglement

The emulator can measure something that a real quantum computer can only measure with great effort, namely how entangled the two halves of the chain are. Cut the ring into a part $A$ (qubits 1 to $L/2$) and a part $B$ (the rest). Every state can be written in its **Schmidt decomposition**

$$\psi = \sum_{m} \Lambda_m\, \lvert a_m \rangle \otimes \lvert b_m \rangle,$$

with Schmidt values $\Lambda_m \ge 0$ whose squares add up to 1, and with orthonormal states $\lvert a_m \rangle$ of $A$ and $\lvert b_m \rangle$ of $B$.<d-footnote>This is the singular value decomposition of the matrix $\Psi$ defined below, with the singular values $\Lambda_m$. See Nielsen and Chuang, Section 2.5.</d-footnote> If only one $\Lambda_m$ is nonzero, the halves are independent. The more Schmidt values are needed, the more entangled they are.

<div class="box-definition" markdown="1" id="def-1-6">

**Definition 1.6.** The **entanglement entropy** of the cut between $A$ and $B$ is

$$S := -\sum_m \Lambda_m^2 \ln \Lambda_m^2.$$

</div>

<span id="eg-1-4"></span>**Example 1.4.** A product state has a single Schmidt value $\Lambda_1 = 1$, so $S = 0$. The Bell state $(\lvert 00 \rangle + \lvert 11 \rangle)/\sqrt{2}$ on two qubits has $\Lambda_1 = \Lambda_2 = 1/\sqrt{2}$, so

$$S = -2 \cdot \frac{1}{2} \ln \frac{1}{2} = \ln 2.$$

In general $S \le (L/2) \ln 2$, which is about $5.5$ for $L = 16$, reached when all $2^{L/2}$ Schmidt values are equal.

To compute the Schmidt values, write $n = a + 2^{L/2} b$, where the low bits $a$ belong to $A$ and the high bits $b$ to $B$, and arrange the amplitudes into a $2^{L/2} \times 2^{L/2}$ matrix $\Psi_{ab} := \psi_n$. Julia stores matrices column by column, so this is exactly what `reshape` does, for free. Then $\Lambda_m^2$ are the eigenvalues of $\rho_A := \Psi\Psi^\dagger$, the reduced density matrix of $A$. The matrix product runs on the GPU, and the small eigenvalue problem on the CPU in double precision.

```julia
function entanglement_entropy(ψ::AbstractMatrix; cut::Integer=nqubits(ψ) ÷ 2)
    L = nqubits(ψ)
    (cut == 0 || cut == L) && return zeros(size(ψ, 2))
    dA, dB = 2^cut, 2^(L - cut)
    small = dA <= dB                          # ρ_A and ρ_B have the same nonzero spectrum
    S = zeros(size(ψ, 2))
    for c in 1:size(ψ, 2)
        Ψ = reshape(ψ[:, c], dA, dB)
        ρ = small ? Ψ * Ψ' : transpose(Ψ) * conj(Ψ)
        λ = eigvals(Hermitian(ComplexF64.(to_host(ρ))))
        S[c] = -sum(p * log(p) for p in λ if p > 0; init=0.0)
    end
    return S
end
```

{% include figure.liquid path="assets/img/projects/quantum_emulator/quench_entanglement.png" class="img-fluid" zoomable=true caption="Half-chain entanglement entropy $S(t)$ for the same quenches ($L = 16$, $\Delta t = 0.1$). Left, $h_z = 0$. Right, $h_x = 0.2$ with three longitudinal fields. Again the vertical scales differ by a factor of about thirty." %}

Without confinement the entropy grows quickly, to $S(25) = 0.32$, $0.86$ and $1.50$ for $h_x = 0.25$, $0.5$ and $0.75$, before the finite ring makes it wobble. With confinement it stays below $0.06$ and just oscillates. The picture of flying kinks explains both. A pair of kinks created together is entangled, and when its two members end up on opposite sides of the cut, they carry that entanglement across it. Free kinks cross the cut in ever larger numbers, so $S$ grows. Confined kinks stay close together, rarely straddle the cut, and so the entanglement stays small. Confinement does not just slow the dynamics down. It also keeps the state simple.

---

## Mesons Made of Domain Walls

Let us take the string seriously. Two kinks with $\ell$ flipped spins between them cost $4J + 2h_z\ell$, so the energy grows linearly with their distance. In particle physics, the force between a quark and an antiquark behaves the same way at large distances, and that is why quarks only appear in bound states. The bound states of two kinks are the Ising chain's **mesons**, and their energies are its **meson masses**. Kormos and his collaborators showed that these masses can be read off the magnetisation after a quench<d-cite key="kormos2017realtime"></d-cite>. The reason is a general fact about quenches.

<div class="box-theorem" markdown="1" id="thm-1-4">

**Theorem 1.4.** Let $H$ have eigenstates $\lvert k \rangle$ with energies $E_k$, let $c_k := \langle k \vert \psi(0) \rangle$ and let $O$ be an observable. Then

$$\langle O \rangle(t) = \sum_{k, l} \overline{c_k}\, c_l\, \langle k \vert O \vert l \rangle\, e^{i(E_k - E_l)t}.$$

So $\langle O \rangle(t)$ only oscillates with the frequencies $\lvert E_k - E_l \rvert$ of pairs of eigenstates that the initial state overlaps with.

</div>

{% details Proof %}

Expand the initial state in the eigenbasis. Then

$$\begin{aligned} \psi(0) &= \sum_l c_l \lvert l \rangle, \\ \psi(t) &= e^{-iHt}\psi(0) = \sum_l c_l\, e^{-iE_l t} \lvert l \rangle, \end{aligned}$$

and

$$\begin{aligned} \langle O \rangle(t) &= \langle \psi(t) \vert O \vert \psi(t) \rangle \\ &= \sum_{k, l} \overline{c_k e^{-iE_k t}}\, c_l e^{-iE_l t} \langle k \vert O \vert l \rangle \\ &= \sum_{k,l} \overline{c_k}\, c_l\, \langle k \vert O \vert l \rangle\, e^{i(E_k - E_l)t}. \end{aligned}$$

The terms with $k = l$ do not depend on $t$, and the terms $(k, l)$ and $(l, k)$ are complex conjugates of each other, so together they give a real oscillation with frequency $\lvert E_k - E_l \rvert$.

{% enddetails %}

Our initial state is close to the ground state, so the strongest terms pair the ground state $\lvert 0 \rangle$ with the lightest excitations above it, which are single mesons at rest. Their frequencies are the meson masses $m_n := E_n - E_0$. The weaker terms between two mesons give the differences $m_n - m_k$.

To see the frequencies, we run the Trotter circuit to $t = 200$ with $\Delta t = 0.05$ and take the power spectrum of $M(t)$, which is $\lvert \hat{M}(\omega) \rvert^2$ with

$$\hat{M}(\omega) := \sum_{j=0}^{N-1} w_j\, \big(M(t_j) - \bar{M}\big)\, e^{i\omega t_j}\, \Delta t,$$

with the weights

$$w_j = \sin^2\frac{\pi j}{N - 1}.$$

Here $t_j$ are the $N$ sample times and $\bar{M}$ is the weighted mean of $M$. The weights form a **Hann window**, which tapers the signal smoothly to zero at both ends, so that the abrupt start and stop of the time series do not smear every peak into a forest of side lobes. A run of length $t_{\max}$ can only separate frequencies that differ by more than about $2\pi/t_{\max} \approx 0.03$. We evaluate the sum directly on a fine grid of $\omega$, which costs next to nothing for a few thousand samples ([`src/analysis.jl`](https://github.com/songofphysics/MLab/blob/main/quantum_emulator/src/analysis.jl)).

```julia
function power_spectrum(t, y, ω; window::Symbol=:hann, subtract_mean::Bool=true)
    N = length(t)
    w = window === :hann ? [sin(π * (k - 1) / (N - 1))^2 for k in 1:N] : ones(N)
    ỹ = subtract_mean ? y .- sum(w .* y) / sum(w) : collect(float.(y))
    dt = (t[end] - t[1]) / (N - 1)
    return [abs2(sum(w[k] * ỹ[k] * cis(Ω * t[k]) for k in 1:N) * dt) for Ω in ω]
end
```

As an independent check we also compute the masses exactly. Diagonalising $H$ on all $2^{16} = 65\,536$ states would be slow, but we do not need all of them. Shifting every spin by one site around the ring does not change $H$, and it does not change the initial state either, so the evolution never leaves the states that are themselves unchanged by the shift. These are the **momentum-zero** states. Each one is an equal superposition of a bit string and all of its cyclic shifts,

$$\lvert \tilde r \rangle := \frac{1}{\sqrt{N_r}} \sum_{j=0}^{N_r - 1} \mathrm{rot}^j \lvert r \rangle,$$

where $N_r$ is the number of distinct shifts of $r$. For $L = 16$ there are only 4116 of them, few enough for a dense diagonalisation ([`src/spectrum.jl`](https://github.com/songofphysics/MLab/blob/main/quantum_emulator/src/spectrum.jl)).

```julia
function sector_hamiltonian(s::MomentumZeroSector, J::Real, hx::Real, hz::Real)
    L, D = s.L, length(s)
    H = zeros(D, D)
    for (k, r) in enumerate(s.reps)                 # r: smallest bit string of its orbit
        H[k, k] = diag_energy(r, L, Float64(J), Float64(hz), true)
        for q in 0:(L - 1)                          # -h_x X_q flips one bit
            t, Nt = _necklace(r ⊻ (1 << q), L)      # orbit of the flipped string
            H[s.index[t], k] -= hx * sqrt(s.orbit[k] / Nt)
        end
    end
    return Symmetric(H)
end
```

The factor $\sqrt{N_r/N_t}$ comes from the normalisations of the two superpositions. The masses are then the eigenvalue differences $E_n - E_0$ of the states that actually show up in $M(t)$, that is, with a nonzero weight in [Theorem 1.4](#thm-1-4).

{% include figure.liquid path="assets/img/projects/quantum_emulator/meson_spectrum.png" class="img-fluid" zoomable=true caption="Meson spectroscopy for $L = 16$, $h_x = 0.2$ and $h_z = 0.15, 0.3, 0.45$ (columns), from the Trotter circuit with $\Delta t = 0.05$ up to $t = 200$. Top row, the first 40 time units of $M(t)$. Bottom row, the power spectrum of the whole run with a Hann window, on a logarithmic scale. Dashed lines mark the exact meson masses $m_n$ from diagonalisation in the momentum-zero sector, dotted lines their differences $m_n - m_k$." %}

Every peak sits on a line. The masses from both methods are listed below. The power spectrum and the diagonalisation agree to about $2 \times 10^{-4}$, which is well below the frequency resolution because a peak's centre can be located far more precisely than its width. Running the same analysis for $L = 18$ on the GPU gives the same masses to about $10^{-11}$, so the size of the ring hardly affects them. The exact $M(t)$ from the diagonalisation and the Trotter $M(t)$ differ by at most $3.4 \times 10^{-4}$ over the whole run.

| $h_z$  | meson | exact mass $m_n$ | spectral peak | Airy estimate |
| ------ | ----- | ---------------- | ------------- | ------------- |
| $0.15$ | 1     | $3.9857$         | $3.9856$      | $4.03$        |
| $0.15$ | 2     | $4.5129$         | $4.5128$      | $4.65$        |
| $0.15$ | 3     | $4.9036$         | $4.9034$      | $5.16$        |
| $0.15$ | 4     | $5.2293$         | $5.2291$      | $5.61$        |
| $0.30$ | 1     | $4.4182$         | $4.4181$      | $4.52$        |
| $0.30$ | 2     | $5.2047$         | $5.2046$      | $5.51$        |
| $0.45$ | 1     | $4.7818$         | $4.7816$      | $4.93$        |
| $0.45$ | 2     | $5.8227$         | $5.8225$      | $6.23$        |

The last column comes from a back-of-the-envelope model of a meson, which explains where these numbers come from.

<span id="eg-1-5"></span>**Example 1.5 (a meson on the back of an envelope).** At $h_z = 0$ a single kink is a free particle with the energy

$$\varepsilon(k) = 2J\sqrt{1 - 2\frac{h_x}{J}\cos k + \frac{h_x^2}{J^2}}$$

at momentum $k$<d-cite key="kormos2017realtime"></d-cite>. Its minimum is the **kink mass** $\Delta = 2(J - h_x)$, which is $1.6$ for $h_x = 0.2$. Expanding for small $k$ gives

$$\varepsilon(k) \approx \Delta + \frac{k^2}{2m^\ast}, \qquad m^\ast = \frac{J - h_x}{2 J h_x} = 2,$$

with the **effective mass** $m^\ast$. Two kinks at rest as a pair carry momenta $k$ and $-k$, so their kinetic energy is $k^2/m^\ast = p^2/(2\mu)$ with $p = k$ and the **reduced mass** $\mu = m^\ast/2 = 1$. The string adds the potential $\chi \ell$ with the **string tension** $\chi = 2h_z$, and the kinks cannot pass through each other, so the wavefunction vanishes at $\ell = 0$. That is a particle in a linear potential next to a wall, and its energies are $(\chi^2/(2\mu))^{1/3} z_n$, where $z_1 \approx 2.338$, $z_2 \approx 4.088$, $z_3 \approx 5.521$ and $z_4 \approx 6.787$ are the zeros of the Airy function $\mathrm{Ai}$. So

$$m_n \approx 2\Delta + \left(\frac{\chi^2}{2\mu}\right)^{1/3} z_n.$$

For $h_z = 0.15$ this gives $m_1 \approx 3.2 + 0.356 \times 2.338 \approx 4.03$, against the exact $3.986$.

{% details Derivation of the Airy energies %}

The relative motion of the two kinks obeys the Schrödinger equation

$$-\frac{1}{2\mu}\phi''(\ell) + \chi\ell\,\phi(\ell) = E\,\phi(\ell), \qquad \ell \gt 0,$$

with $\phi(0) = 0$ and $\phi(\ell) \to 0$ as $\ell \to \infty$, where we treat $\ell$ as continuous, which is reasonable when the meson is much wider than one site. Substitute $\ell = s\,y$ with the length $s := (2\mu\chi)^{-1/3}$ and write $E = \chi s\, \epsilon$. The length is chosen so that $1/(2\mu s^2) = \chi s$, and dividing the equation by $\chi s$ gives

$$-\phi''(y) + (y - \epsilon)\,\phi(y) = 0.$$

With $u = y - \epsilon$ this is the Airy equation $\phi^{\prime\prime} = u\,\phi$, whose solutions are combinations of $\mathrm{Ai}(u)$ and $\mathrm{Bi}(u)$. $\mathrm{Bi}$ grows without bound as $u \to \infty$, so the decay condition leaves $\phi(y) = \mathrm{Ai}(y - \epsilon)$. The wall condition $\phi(0) = \mathrm{Ai}(-\epsilon) = 0$ means that $-\epsilon$ is a zero of $\mathrm{Ai}$. All zeros of $\mathrm{Ai}$ are negative, $-z_1 \gt -z_2 \gt \cdots$, so $\epsilon = z_n$ and

$$E_n = \chi s\, z_n = \frac{\chi^{2/3}}{(2\mu)^{1/3}}\, z_n = \left(\frac{\chi^2}{2\mu}\right)^{1/3} z_n.$$

Adding the rest energy $2\Delta$ of the two kinks gives the formula.

{% enddetails %}

The estimate gets the lightest meson right to within about 3 per cent at all three fields, and it captures how the binding energy grows with the field, as $h_z^{2/3}$. It overshoots the heavier mesons more and more. That is no surprise, because a heavier meson has kinks with larger momenta, and there the true kink energy $\varepsilon(k)$ bends below the parabola we replaced it with. The idea that confinement turns the Ising chain's kinks into an Airy spectrum of mesons goes back to McCoy and Wu, who found it in the continuum version of the model<d-cite key="mccoy1978twodimensional"></d-cite>.<d-footnote>The magnetisation of the vacuum is slightly less than 1 when $h_x \neq 0$, which reduces the string tension a little. Including that correction changes the estimates in the table by about $0.01$ or less.</d-footnote>

---

## Measuring Like a Quantum Computer

Everything so far used the full state. A real quantum computer never shows us the state. Each run of the circuit ends with a measurement that returns one bit string, drawn with probability $\lvert \psi_n \rvert^2$, and then the state is gone. Such a run is called a **shot**. To estimate $M(t)$ at one time, we run the circuit up to that time $N$ times and average. The emulator can mimic this, which tells us how many shots an experiment would need.

Drawing a shot is a textbook exercise in sampling. Add up the probabilities into the cumulative distribution

$$F(n) := \sum_{m=0}^{n} \lvert \psi_m \rvert^2,$$

draw a uniform random number $u$ in $(0, 1]$, and return the first $n$ with $F(n) \ge u$. On the GPU, every shot is one thread doing a binary search through $F$, which takes about $L$ steps ([`src/sampling.jl`](https://github.com/songofphysics/MLab/blob/main/quantum_emulator/src/sampling.jl)).

```julia
@kernel function _search_kernel!(out, @Const(F), @Const(u))
    s, c = @index(Global, NTuple)            # shot s of column c
    @inbounds begin
        x = u[s, c] * F[size(F, 1), c]       # scale u by the total, in case ‖ψ‖ ≠ 1
        lo = 1
        hi = size(F, 1)
        while lo < hi                        # first index with F ≥ x
            mid = (lo + hi) >>> 1
            if F[mid, c] < x
                lo = mid + 1
            else
                hi = mid
            end
        end
        out[s, c] = lo - 1                   # the basis index n
    end
end

function sample_bitstrings(ψ::AbstractMatrix, nshots::Integer; rng::AbstractRNG=Random.default_rng())
    dev = device_of(ψ)
    F = cumsum(Float64.(abs2.(ψ)); dims=1)
    u = on_device(rand(rng, Float64, nshots, size(ψ, 2)), dev)
    out = on_device(zeros(Int, nshots, size(ψ, 2)), dev)
    _search_kernel!(get_backend(ψ))(out, F, u; ndrange=size(out))
    return to_host(out)
end
```

The random numbers come from a seeded generator on the CPU, so the CPU and the GPU draw the same shots for the same seed. Each shot measures all $L$ qubits at once, so from shot $s$, with measured bits $b_1, \dots, b_L$, we take the chain average

$$\bar z_s := \frac{1}{L}\sum_{i=1}^{L} (1 - 2b_i),$$

and estimate $M$ by the mean of $\bar z_s$ over the $N$ shots. The shots are independent, so the statistical error of the mean is the standard deviation of a single $\bar z_s$ divided by $\sqrt{N}$.

Real qubits are also misread now and then. A simple model is that a qubit in state 1 decays to 0 during the measurement, so that a 1 is read as 0 with some probability $p_{\text{err}}$, independently for each qubit and shot. This does not just add noise. It pushes the estimate in one direction.

<div class="box-theorem" markdown="1" id="thm-1-5">

**Theorem 1.5 (readout bias).** If every 1 is read as 0 independently with probability $p := p_{\text{err}}$, the measured magnetisation $\tilde{M}$ has the expectation value

$$\mathbb{E}[\tilde{M}] = M + p\,(1 - M),$$

and the corrected estimate $(\tilde{M} - p)/(1 - p)$ has the expectation value $M$ for every $p \lt 1$.

</div>

{% details Proof %}

Fix a qubit $i$. Without readout errors it is measured as 1 with probability $P_i := (1 - \langle Z_i \rangle)/2$, because $\langle Z_i \rangle = (1 - P_i) - P_i$. With readout errors it is read as 1 only if it was 1 and was not misread, which has probability $(1 - p)P_i$ by independence. The read value $\tilde{z}_i = 1 - 2\tilde{b}_i$ therefore has the mean

$$\begin{aligned} \mathbb{E}[\tilde{z}_i] &= 1 - 2(1 - p)P_i = 1 - (1 - p)(1 - \langle Z_i \rangle) \\ &= \langle Z_i \rangle + p\,(1 - \langle Z_i \rangle). \end{aligned}$$

Averaging over $i$ and over shots is linear, so $\mathbb{E}[\tilde{M}] = M + p(1 - M)$. Solving this linear relation for $M$ gives $M = (\mathbb{E}[\tilde M] - p)/(1 - p)$, and by linearity again $\mathbb{E}[(\tilde{M} - p)/(1 - p)] = M$.

{% enddetails %}

So the bias is largest where the magnetisation is small, and it does not shrink with more shots. The correction removes it, but only if we know $p_{\text{err}}$, which in practice means calibrating the device first. For our quench the signal is small. With $h_x = 0.2$ and $h_z = 0.3$, $M(t)$ wiggles around $0.99$ with a standard deviation of only about $0.0045$ over time, so a sensible target is a statistical error of 10 per cent of that.

{% include figure.liquid path="assets/img/projects/quantum_emulator/sampled_magnetisation.png" class="img-fluid" zoomable=true caption="Simulated measurements for $L = 12$, $h_x = 0.2$, $\Delta t = 0.1$, with independent shots at every time step. Left, the exact $M(t)$ at $h_z = 0.3$ and the estimates from $N = 1000$ and $10\,000$ shots per time ($\pm 1$ standard error). Middle, the root mean square error of the estimate over $0 \le t \le 25$ against $N$, for three longitudinal fields, with a line proportional to $1/\sqrt{N}$. Right, the error with readout errors for $N = 10\,000$ at $h_z = 0.3$, without and with the correction of Theorem 1.5, and the target of 10 per cent of the signal (dotted)." %}

The error falls like $1/\sqrt{N}$, as it must, and reaching the target takes about $10^4$ shots per time point. At 250 time points, that is a few million runs of the circuit for one curve, which gives a feel for why experiments on quantum hardware take so long. Readout errors up to about $p_{\text{err}} \approx 0.03$ to $0.05$ keep the bias below the target. Beyond that the uncorrected estimate drifts away, while the corrected one stays at the statistical floor.

---

## Running It on a GPU

The emulator is a small Julia package<d-cite key="srinivasan2026quantumemulator"></d-cite>. The same kernels run on the CPU or on an NVIDIA GPU through [KernelAbstractions.jl](https://github.com/JuliaGPU/KernelAbstractions.jl) and [CUDA.jl](https://github.com/JuliaGPU/CUDA.jl), and a script for each figure on this page writes the figure and the numbers behind it. Four choices make it work on a modest laptop GPU.

**1. Batches.** A register is a matrix with one state per column, and every kernel takes the column as its second index. All six quenches of the [quench section](#after-the-quench) run in one launch per gate layer, which keeps the GPU busy even for small chains.

**2. One thread per pair.** Gates use [Theorem 1.1](#thm-1-1) with one thread per pair of amplitudes, and the diagonal layer and the measurements use one thread per amplitude. No thread ever writes where another one reads, so there is nothing to synchronise.

**3. Single precision, with a safety net.** Consumer GPUs are slow at 64-bit arithmetic. The GTX 1050 runs it about 32 times slower than 32-bit arithmetic. So on the GPU the amplitudes are stored as two 32-bit numbers. The rounded gate entries are then not exactly unitary, and the norm of the state would slowly drift away from 1 over many gates. The `evolve!` function above therefore measures the norm before and after and rescales the state at the end. The tests check that after 250 Trotter steps the amplitudes still agree with the double-precision CPU result to $5 \times 10^{-5}$. The exact references, the Chebyshev evolution and the diagonalisation, always use double precision.

**4. Use the GPU only when it pays.** Launching a kernel has a fixed cost. With `--device auto` the program uses the GPU only when the batch holds at least $2^{16}$ amplitudes, and the CPU otherwise.

How much faster is the GPU? On a laptop with an Intel Core i5-8300H (8 threads) and an NVIDIA GeForce GTX 1050 with 4 GB of memory, for a batch of six states, the times per call are these.

| Qubits $L$ | Trotter step, CPU | Trotter step, GPU | speed-up    | $M$ and $C(x)$, speed-up | entropy, speed-up |
| ---------- | ----------------- | ----------------- | ----------- | ------------------------ | ----------------- |
| $10$       | $0.75$ ms         | $0.38$ ms         | $2\times$   | $0.1\times$              | $0.6\times$       |
| $14$       | $4.0$ ms          | $1.2$ ms          | $3.2\times$ | $1.7\times$              | $1.3\times$       |
| $18$       | $106$ ms          | $12$ ms           | $8.9\times$ | $4.6\times$              | $1.1\times$       |
| $20$       | $512$ ms          | $51$ ms           | $10\times$  | $5.8\times$              | $0.9\times$       |
| $22$       | $2.2$ s           | $0.22$ s          | $10\times$  | $6.3\times$              | $1.3\times$       |

For $L \ge 18$ the Trotter step is about ten times faster on the GPU, and the measurements about six times. The entanglement entropy barely gains, because most of its time goes into the eigenvalue problem, which runs on the CPU. For small chains the CPU wins, since the GPU spends most of its time waiting for kernels to launch. The memory is the real limit. A batch of six states of 24 qubits takes about 0.8 GB, and with the measurement buffers that just fits into 4 GB.

To run everything yourself, see the [README](https://github.com/songofphysics/MLab/tree/main/quantum_emulator). `bash setup.sh` installs Julia and the packages, `bash run.sh test` runs the tests, and `bash run.sh figures` makes every figure on this page.

---

## Final Remarks

We built a quantum computer out of an ordinary one, at the price of memory that doubles with every qubit. Gates turned out to be cheap once we stopped writing them as giant matrices and treated them as updates of pairs of amplitudes. The Ising chain became a circuit through the Trotter decomposition, and an exact Chebyshev reference showed its error shrinking like $\Delta t^2$. Then the physics took over. A longitudinal field bound the kinks into mesons, froze the spread of correlations and entanglement, and left its fingerprint in the frequencies of the magnetisation, where the masses could be read off to four digits. Finally, sampling shots showed how much harder the same experiment is when all we get to see is a list of bit strings.

The emulator's limit is the one Feynman pointed out. Somewhere around 30 qubits the memory of a laptop runs out, and around 50 even the largest supercomputers cannot store the state. Real quantum processors have already gone past that point. So when a quantum computer reports a result that no classical computer can check, how should we decide whether to believe it?

---

## Further Reading

The ideas on this page sit where quantum computing and many-body physics meet. These are good places to continue.

- Michael A. Nielsen and Isaac L. Chuang, _Quantum Computation and Quantum Information_, 10th anniversary edition<d-cite key="nielsen2010quantum"></d-cite>. A widely used textbook on quantum computing. Its chapters on qubits, gates and measurement, and its section on the simulation of quantum systems, cover the first half of this page in much more depth.
- Richard P. Feynman, "Simulating physics with computers"<d-cite key="feynman1982simulating"></d-cite>. The talk that started the field. It is short, informal, and still a pleasure to read.
- Seth Lloyd, "Universal quantum simulators"<d-cite key="lloyd1996universal"></d-cite>. The paper that turned Feynman's idea into an algorithm, using the Trotter decomposition of [Definition 1.4](#def-1-4).
- Márton Kormos, Mario Collura, Gábor Takács and Pasquale Calabrese, "Real-time confinement following a quantum quench to a non-integrable model"<d-cite key="kormos2017realtime"></d-cite>. The source of the confinement physics on this page, with the frozen correlations and the meson masses in the magnetisation. It is [free on arXiv](https://arxiv.org/abs/1604.03571).
- Joseph Vovrosh and Johannes Knolle, "Confinement and entanglement dynamics on a digital quantum computer"<d-cite key="vovrosh2021confinement"></d-cite>. The same quench run as a Trotter circuit on IBM quantum hardware, including the suppression of entanglement. It is [free to read](https://doi.org/10.1038/s41598-021-90849-5).
- Frank Arute and collaborators, "Quantum supremacy using a programmable superconducting processor"<d-cite key="arute2019quantum"></d-cite>. The experiment in which a quantum processor sampled from random circuits of 53 qubits, beyond what a full-state emulator like this one can follow. It is [free on arXiv](https://arxiv.org/abs/1910.11333).
