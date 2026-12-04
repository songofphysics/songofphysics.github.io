---
layout: distill
title: Traffic Forecast
description: "Traffic jams from simple rules: the ASEP and the Nagel–Schreckenberg model"
img: assets/img/projects/traffic_forecast/nasch_spacetime.png
importance: 2
category: fun
related_publications: false
giscus_comments: false
date: 2023-09-27

authors:
  - name: Sangeet. S
    url: "https://songofphysics.github.io/bio/"
    affiliations:
      name: University of Cologne

bibliography: 7_project.bib

toc:
  - name: The Simplest Traffic Jam
  - name: Who Moves First?
  - name: Open Roads and Phase Transitions
  - name: Cars That Speed Up
  - name: How Fast Does a Jam Travel?
  - name: Slow-to-Start Drivers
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

Everyone who has sat on a motorway has met the jam with no cause. There is no accident, no roadworks and no lane closure, and yet the traffic grinds to a halt, crawls along for a while and then clears up as if nothing ever happened. So where did it come from?

Physicists love this question because it smells of **emergence**, a large-scale pattern (the jam) that no single driver intends, produced by many agents following simple local rules. The game is to throw away almost everything we know about real cars and drivers and keep only the bare minimum. Cars become particles on a line of boxes, drivers become a handful of rules with a pinch of randomness, and then we let a computer run thousands of these little worlds to see which features of real traffic survive such a brutal simplification. More of them survive than you would think.

We will meet two models. The **asymmetric simple exclusion process** (ASEP) is the simplest possible model of particles queuing along a line. The **Nagel–Schreckenberg model** (NaSch) adds acceleration, so that cars have a speed, and it already produces jams out of nothing. The models and most of the parameters follow an earlier report<d-cite key="srinivasan2023agent,cologne2023mlab"></d-cite>, and every figure on this page comes from a [Julia](https://julialang.org/) package that runs on a CPU or an NVIDIA GPU<d-cite key="srinivasan2026trafficforecast"></d-cite>. The code that matters sits right next to the idea it implements, so the page can be read as physics, as code, or both. The snippets are excerpts from the package, trimmed a little for reading, and each one links to its file.

---

## The Simplest Traffic Jam

Picture a single-lane road chopped into $L$ boxes, or **sites**, numbered $1, 2, \dots, L$, each just long enough for one car. A site is either empty or holds exactly one car, and cars only ever drive to the right. We join the two ends into a ring, so that a car leaving site $L$ pops up again at site $1$. A ring is a silly model of a motorway, but it makes a very convenient laboratory, because the number of cars never changes.

<div class="box-definition" markdown="1" id="def-1-1">

**Definition 1.1.** A **ring road** of length $L$ with $N$ cars is described by its **configuration** $\eta = (\eta_1, \dots, \eta_L)$, where $\eta_i := 1$ if site $i$ holds a car and $\eta_i := 0$ if it is empty, and $\sum_i \eta_i = N$. Site $L + 1$ means site $1$. The **density** is $\rho := N / L$.

The **asymmetric simple exclusion process** (ASEP) with **hopping probability** $q \in (0, 1]$ is the rule that, when a car is updated, it moves one site to the right with probability $q$ if that site is empty, and otherwise stays where it is.

</div>

In words, cars try to move forward, sometimes hesitate (with probability $1 - q$) and never pile on top of each other. That last rule, **exclusion**, is the only way in which cars interact, and all the interesting physics comes out of it. The ASEP is often called the Ising model of traffic<d-footnote>The <strong>Ising model</strong> of magnetism plays the same role in equilibrium statistical physics, as the simplest model that still shows the collective behaviour we care about. The ASEP is its counterpart far from equilibrium, where a current flows through the system forever.</d-footnote>, and for the same reason, since it is the simplest model that still has something to say.

In the code a road is a column of small integers, one per site. An empty site stores $-1$ and an occupied one stores the velocity of its car, which for the ASEP is just $0$ or $1$. Many roads sit side by side as the columns of one matrix, for reasons that will become clear in the [GPU section](#running-it-on-a-gpu), and the cars start at rest, either on random sites or evenly spaced.

```julia
const EMPTY = Int8(-1)        # an empty site, otherwise the velocity of the car on it

road = fill(EMPTY, L, R)      # R roads of L sites, one road per column
n = round(Int, ρ * L)         # number of cars on road r
sites = init === :even ? [1 + fld((k - 1) * L, n) for k in 1:n] : Random.randperm(rng, L)[1:n]
road[sites, r] .= Int8(0)     # cars start at rest
```

(From [`src/road.jl`](https://github.com/songofphysics/MLab/blob/main/traffic_forecast/src/road.jl), where all of the engine lives.)

Notice what [Definition 1.1](#def-1-1) leaves out. It says what happens when a car is updated, but not _when_ each car is updated or in what order. We will see in the [next section](#who-moves-first) that this is far from a boring detail.

The quantity traffic engineers care about is how many cars get through.

<div class="box-definition" markdown="1" id="def-1-2">

**Definition 1.2.** The **current** (or **flux**) $J$ is the average number of cars that cross a given bond between two neighbouring sites in one time step. On a ring all bonds are alike, so $J$ is also the total distance travelled by all cars in one step, divided by $L$. Equivalently, $J = \rho \langle v \rangle$, where $\langle v \rangle$ is the average velocity of a car in sites per step.

The graph of $J$ against $\rho$ is the **fundamental diagram**.

</div>

The simulation measures exactly this. Every time a car on site $i$ moves by `vnew` sites it adds `vnew` to a counter for that site, and at the end the total distance travelled on each road is divided by $L$ and by the number of measured steps.

```julia
measure && (flux[i, r] += vnew)      # inside every car update

function current(b::RoadBatch)
    moved = vec(to_host(sum(b.flux; dims=1)))      # total distance travelled on each road
    isperiodic(b) && return moved ./ (Float64(b.L) * b.tmeas)
    # ... open roads, see below
end
```

We can already guess the shape of the fundamental diagram. An empty road ($\rho = 0$) carries nothing, and neither does a road packed bumper to bumper ($\rho = 1$), because nobody can move. So somewhere in between there is a density that lets the most cars through. Finding the exact curve, and seeing how it depends on the rules, is the business of the next section.

---

## Who Moves First?

Suppose all cars want to move at the same moment. Who goes first? A computer has to decide, and there are several perfectly reasonable choices.

<div class="box-definition" markdown="1" id="def-1-3">

**Definition 1.3.** One **time step** of an **update scheme** updates the cars by the rule of [Definition 1.1](#def-1-1) in one of the following ways.

1. **Parallel update.** All cars are updated at once, each looking at the configuration from the start of the step.
2. **Sequential update.** Cars are updated one at a time, from the rear to the front (starting with the car nearest site $1$), each seeing the road as it is at that moment.
3. **Backward sequential update.** Cars are updated one at a time from the front to the rear (starting with the car nearest site $L$).
4. **Shuffle update.** Every car is updated exactly once, in a new random order in every step.
5. **Random sequential update.** A site is picked uniformly at random, $L$ times per step, with repetition. If the picked site holds a car, that car is updated. So each car is updated once per step _on average_, but some are updated twice and some not at all.

</div>

<span id="eg-1-1"></span>**Example 1.1.** Take $q = 1$, so that nobody hesitates, and look at three sites holding the pattern $\bullet\,\bullet\,\circ$, with cars on the first two sites and the third one empty.

- With **parallel** update the front car sees an empty site and moves. The rear car looks at the _old_ configuration, sees the front car still in place and stays put, so we end up with $\bullet\,\circ\,\bullet$.
- With **sequential** update the rear car goes first, finds the front car in its way and stays. Then the front car moves, and we get $\bullet\,\circ\,\bullet$ again, the same as parallel.
- With **backward sequential** update the front car goes first and moves. Now the rear car finds an empty site and moves too, which gives $\circ\,\bullet\,\bullet$. The whole platoon moved as one block!
- With **random sequential** update anything can happen. If the front car is picked before the rear one we get the backward result, and if only the rear car is picked nothing moves at all.

So the update scheme is part of the model and not some programming convenience. It decides whether a queue of cars can drive off together (backward sequential) or has to dissolve one car at a time, which is much closer to how real queues behave.

<span id="rem-1-1"></span>**Remark 1.1.** [Example 1.1](#eg-1-1) is no coincidence. In the sequential scheme, when a car is updated, the car in front of it has not been updated yet, so it sees exactly the configuration from the start of the step, just as in the parallel scheme. The only exception is the car nearest site $L$, whose leader sits just past site $1$ and has already moved. So on a long ring sequential and parallel update give the same current, up to this single seam.

### The schemes in code

Every scheme uses the same rule for a single car and differs only in the order of the calls. That rule is the NaSch rule of [Definition 1.5](#def-1-5), which with $v_{\max} = 1$ is exactly the ASEP rule ([Theorem 1.4](#thm-1-4)). So for now it is enough to know that `_new_velocity` returns $1$ if the car hops and $0$ if it does not, and that `_gap` counts the empty sites in front of it. A sequential update changes the road in place, so the car empties its old site and writes its new velocity on the site it lands on.

```julia
@inline function _update_car!(road, flux, exited, i, r, vmax, p, p0, β, L, periodic, u, u_exit, measure)
    v = Int32(road[i, r])
    v == EMPTY && return nothing                 # an empty site does nothing
    # ... the last site of an open road, see the next section
    vnew = _new_velocity(v, _gap(road, i, r, vmax, L, periodic), vmax, p, p0, u)
    j = i + vnew                                 # move
    j > L && (j -= L)                            # wrap around the ring
    road[i, r] = EMPTY
    road[j, r] = vnew % Int8
    measure && (flux[i, r] += vnew)
    return nothing
end
```

Here `u` is a uniform random number in $[0, 1)$, and we will see where it comes from at the [end of the page](#running-it-on-a-gpu). The sequential, backward sequential and shuffle schemes list the cars from the rear to the front, shuffle the list for the shuffle update, and then walk through it forwards or backwards. Cars that have not been updated yet have not moved, and a car only ever moves into empty sites, so the site numbers in the list stay valid for the whole step. Random sequential update skips the list and picks $L$ sites at random instead. This is the ring-road part of the kernel that does all four.

```julia
if scheme == _RAND
    for s in 1:L                                 # L random picks, with repetition
        i = Int(rand_index(seed, r, counter(t, SLOT_PICK + s), L))
        u = rand_uniform(seed, r, counter(t, s))
        u_b = rand_uniform(seed, r, counter(t, SLOT_BOUNDARY + s))
        _update_car!(road, flux, exited, i, r, vm, pr, p0r, βr, L, periodic, u, u_b, measure)
    end
else
    m = 0
    for i in 1:L                                 # list the cars from rear to front
        if road[i, r] != EMPTY
            m += 1
            order[m, r] = i % Int32
        end
    end
    if scheme == _SHUF                           # Fisher–Yates, a fresh order every step
        for k in m:-1:2
            j = Int(rand_index(seed, r, counter(t, SLOT_SHUFFLE + k), k))
            order[k, r], order[j, r] = order[j, r], order[k, r]
        end
    end
    for s in 1:m                                 # backward sequential starts at the front
        i = Int(order[scheme == _BACK ? m + 1 - s : s, r])
        u = rand_uniform(seed, r, counter(t, s))
        u_b = rand_uniform(seed, r, counter(t, SLOT_BOUNDARY + s))
        _update_car!(road, flux, exited, i, r, vm, pr, p0r, βr, L, periodic, u, u_b, measure)
    end
end
```

The parallel update works differently. Every car reads the _old_ road and writes into a fresh, empty copy, so the order of the updates cannot matter. Two cars can never land on the same site either, because each one stops at most just behind where the car ahead used to be, and that car moves forward too (or stays). Don't worry about `@kernel` and `@index` for now. They turn the body into something that runs once for every site of every road, and we come back to them in the [GPU section](#running-it-on-a-gpu).

```julia
@kernel function _parallel_kernel!(new, flux, ..., @Const(old), ...)
    i, r = @index(Global, NTuple)                # site i of road r
    v = Int32(old[i, r])
    if v != EMPTY
        gap = _gap(old, i, r, vmax[r], L, periodic)
        vnew = _new_velocity(v, gap, vmax[r], p[r], p0[r], rand_uniform(seed, r, counter(t, i)))
        j = i + vnew
        j > L && (j -= L)                        # wrap around the ring
        new[j, r] = vnew % Int8
        measure && (flux[i, r] += vnew)          # distance travelled, for the current
    end
end

# one parallel step: clear the copy, fill it from the old road, swap the two
fill!(b.buffer, EMPTY)
_parallel_kernel!(backend)(b.buffer, ..., b.road, ...; ndrange=size(b.road))
b.road, b.buffer = b.buffer, b.road
```

### Space-time diagrams

The best way to look at a traffic model is a **space-time diagram**, in which each row is a snapshot of the road and time runs downwards. A car is a black square, so a moving car traces a line slanting to the right and a stopped car traces a vertical line. To draw one we run a few unmeasured **burn-in** steps (none here, since we want to watch the start), and then record the road after every step.

```julia
function run!(b::RoadBatch, T::Integer, scheme::UpdateScheme=Parallel(); burnin::Integer=0, record::Bool=false)
    for _ in 1:burnin
        step!(b, scheme; measure=false)
    end
    rec = record ? similar(b.road, size(b.road)..., T) : nothing
    for s in 1:T
        step!(b, scheme)
        record && (view(rec, :, :, s) .= b.road)
    end
    KernelAbstractions.synchronize(get_backend(b.road))
    return record ? to_host(rec) : nothing
end
```

The [script](https://github.com/songofphysics/MLab/blob/main/traffic_forecast/scripts/asep_spacetime.jl) for the figures below builds one road for every pair of $q$ and $\rho$, spaces the cars evenly and records 80 steps.

```julia
b = RoadBatch(opt.L; model=ASEP.(opt.q), density=opt.density, seed=opt.seed, device, init=Symbol(opt.init))
frames = run!(b, opt.steps, scheme; burnin=opt.burnin, record=true)        # (L, roads, steps)
```

{% include figure.liquid path="assets/img/projects/traffic_forecast/asep_spacetime_parallel.png" class="img-fluid" zoomable=true caption="ASEP on a ring of $L = 100$ sites with parallel update, for hopping probabilities $q = 1, 0.5, 0.2$ (rows) and densities $\rho = 0.2, 0.5, 0.8$ (columns). Cars start evenly spaced and at rest, and the first 80 steps are shown (no burn-in). Black is a car and white an empty site." %}

With $q = 1$ everything is perfectly regular. At low density every car flies along at one site per step, at $\rho = 0.5$ we get a perfect checkerboard, and at high density it is the _holes_ that move, backwards, one site per step, like bubbles. Once $q \lt 1$ the hesitation of single drivers produces jams, the black blobs that drift slowly against the traffic. Nobody caused them, and they come and go on their own. This is the jam with no cause in its simplest form.

{% include figure.liquid path="assets/img/projects/traffic_forecast/asep_spacetime_random_sequential.png" class="img-fluid" zoomable=true caption="The same as above with random sequential update. Each car is updated once per step only on average, so even at $q = 1$ the motion is noisy." %}

With random sequential update the picture is much noisier, even at $q = 1$, because now the randomness comes from the order of the updates as well as from the hesitation.

{% details Space-time diagrams for sequential, backward sequential and shuffle update %}

{% include figure.liquid path="assets/img/projects/traffic_forecast/asep_spacetime_sequential.png" class="img-fluid" zoomable=true caption="Sequential update (rear car first). Away from the seam at site $L$ it behaves like parallel update ([Remark 1.1](#rem-1-1))." %}

{% include figure.liquid path="assets/img/projects/traffic_forecast/asep_spacetime_backward_sequential.png" class="img-fluid" zoomable=true caption="Backward sequential update (front car first). Platoons can move as a block, so the traffic flows faster." %}

{% include figure.liquid path="assets/img/projects/traffic_forecast/asep_spacetime_shuffle.png" class="img-fluid" zoomable=true caption="Shuffle update, every car once per step, in a fresh random order each step." %}

{% enddetails %}

### Fundamental diagrams

Now we measure the current, exactly as in [Definition 1.2](#def-1-2). For the random sequential scheme the answer can even be worked out with pen and paper.

<div class="box-theorem" markdown="1" id="thm-1-1">

**Theorem 1.1.** Consider the ASEP on a ring of $L$ sites with $N$ cars, $0 \lt N \lt L$, hopping probability $q$, and random sequential update.

1. The uniform distribution, which gives each of the $\binom{L}{N}$ configurations the same probability, is stationary.
2. In this stationary state the current is

   $$J = \frac{q N (L - N)}{L (L - 1)},$$

   which tends to $J = q \rho (1 - \rho)$ on a long ring with fixed density $\rho = N / L$.

</div>

In plain English, with random sequential update every arrangement of the cars is equally likely in the long run, and the current is $q$ times the chance that a given site holds a car with an empty site in front of it.

{% details Proof %}

We prove the first claim by checking that one random pick preserves the uniform distribution, and then count hops for the second.

**Part 1.** One pick changes the configuration $\eta^\prime$ into $\eta$ with some probability $P(\eta^\prime, \eta)$. The uniform distribution is stationary for $P$ exactly when every configuration receives as much probability as it holds, that is, when

$$\sum_{\eta'} P(\eta', \eta) = 1 \quad \text{for every } \eta.$$

Call a bond $(i, i + 1)$ a **10-bond** of $\eta$ if $\eta_i = 1$ and $\eta_{i+1} = 0$ (a car with a free site ahead), and a **01-bond** if $\eta_i = 0$ and $\eta_{i+1} = 1$. Let $n_{10}(\eta)$ and $n_{01}(\eta)$ be their numbers.

- **Staying put.** A pick moves a car only if it lands on the left end of a 10-bond (probability $1/L$ for each such bond) and the car does not hesitate (probability $q$). So

  $$P(\eta, \eta) = 1 - \frac{q}{L}\, n_{10}(\eta).$$

- **Arriving from elsewhere.** A hop across bond $(i, i + 1)$ turns a 10-bond into a 01-bond and changes nothing else. So $\eta$ can be reached from a different configuration $\eta^\prime$ in one pick exactly when $\eta$ has a 01-bond at $(i, i+1)$ and $\eta^\prime$ is $\eta$ with those two sites swapped. Each such $\eta^\prime$ leads to $\eta$ with probability $q/L$, and there are $n_{01}(\eta)$ of them.

Adding up,

$$\sum_{\eta'} P(\eta', \eta) = 1 - \frac{q}{L} n_{10}(\eta) + \frac{q}{L} n_{01}(\eta).$$

On a ring, $n_{10}(\eta) = n_{01}(\eta)$. Indeed, the cars form blocks of consecutive occupied sites separated by blocks of empty sites, and since $0 \lt N \lt L$ there is at least one of each. Each block of cars starts just after a 01-bond and ends just before a 10-bond, so both numbers equal the number of blocks of cars. Hence the sum is $1$, and the uniform distribution is stationary for one pick. A time step is $L$ picks, so it is stationary for a whole step too.

**Part 2.** In the stationary state, the expected number of hops across a fixed bond $(i, i + 1)$ in one pick is

$$\frac{1}{L} \cdot q \cdot \Pr(\eta_i = 1, \eta_{i+1} = 0),$$

because the pick must land on site $i$, there must be a car there with a free site ahead, and it must not hesitate. A time step has $L$ picks, so

$$J = q \Pr(\eta_i = 1, \eta_{i+1} = 0).$$

Under the uniform distribution, $\Pr(\eta_i = 1) = N/L$. Given that site $i$ holds a car, the other $N - 1$ cars are spread uniformly over the remaining $L - 1$ sites, so site $i + 1$ is empty with probability $(L - N)/(L - 1)$. Multiplying,

$$J = \frac{q N (L - N)}{L (L - 1)} = q \rho (1 - \rho) \frac{L}{L - 1},$$

and the last factor tends to $1$ as $L \to \infty$. $\blacksquare$

{% enddetails %}

The formula $q\rho(1 - \rho)$ is also what we would get by pretending that neighbouring sites are independent, which is why it goes by the name of **mean-field** current. And this is exactly where a lot of sloppy writing about the ASEP goes wrong, by quoting the mean-field formula as _the_ fundamental diagram of the ASEP, full stop. It is exact for random sequential update and nothing else. Every other scheme has its own answer.

<div class="box-theorem" markdown="1" id="thm-1-2">

**Theorem 1.2.** On a long ring, the stationary current of the ASEP with hopping probability $q$ is

$$J_{\text{parallel}} = \frac{1 - \sqrt{1 - 4 q \rho (1 - \rho)}}{2}$$

for parallel update, and

$$J_{\text{backward}} = \frac{q \rho (1 - \rho)}{1 - q \rho}$$

for backward sequential update<d-cite key="schadschneider1993cellular,rajewsky1998asymmetric"></d-cite>.

</div>

Both are larger than $q\rho(1-\rho)$ (for $0 \lt q \lt 1$ and $0 \lt \rho \lt 1$), because in both schemes the cars get in each other's way less. At $q = \rho = 1/2$, for example, the parallel current is $0.146$ against the mean-field $0.125$. By [Remark 1.1](#rem-1-1), sequential update has the same current as parallel.

We do not prove [Theorem 1.2](#thm-1-2) here<d-footnote>The parallel result was first obtained by Schadschneider and Schreckenberg with a "cluster" approximation that happens to be exact for $v_{\max} = 1$, and both results follow from the <em>matrix-product</em> methods compared by Rajewsky, Santen, Schadschneider and Schreckenberg. The proofs need a lot more machinery than this page sets up, so we take the formulas from these papers and test them against the simulation instead.</d-footnote>, but we can test it. The exact currents of both theorems are one-liners in [`src/theory.jl`](https://github.com/songofphysics/MLab/blob/main/traffic_forecast/src/theory.jl), and both the figures and the test suite compare against them.

```julia
J_random_sequential(ρ, q; L=nothing) = L === nothing ? q * ρ * (1 - ρ) : (N = ρ * L; q * N * (L - N) / (L * (L - 1)))
J_parallel_asep(ρ, q) = (1 - sqrt(1 - 4 * q * ρ * (1 - ρ))) / 2
J_backward_sequential(ρ, q) = q * ρ * (1 - ρ) / (1 - q * ρ)
```

The [measurement](https://github.com/songofphysics/MLab/blob/main/traffic_forecast/scripts/asep_fundamental_diagram.jl) runs a whole fundamental diagram as one batch, with one road for every density, every $q$ and every replica. A burn-in lets the roads forget how they started, and then we measure the current on each road and average over the independent replicas, with the standard error of the mean as the error bar.

```julia
ρs = collect(opt.drho:opt.drho:1.0 - opt.drho / 2)
for scheme in ALL_SCHEMES
    b = RoadBatch(opt.L; model=ASEP.(opt.q), density=ρs, replicas=opt.replicas, seed=opt.seed, device)
    run!(b, opt.steps, scheme; burnin=opt.burnin)
    s = summarize(b, current(b))       # mean and standard error over the replicas of each (q, ρ)
    # ... save s and plot it against the exact result
end

# inside summarize, where sel(g) picks out the replicas of one parameter combination g
m = [mean(sel(g)) for g in groups]
s = [length(sel(g)) > 1 ? std(sel(g)) / sqrt(length(sel(g))) : NaN for g in groups]
```

{% include figure.liquid path="assets/img/projects/traffic_forecast/asep_fundamental_diagrams.png" class="img-fluid" zoomable=true caption="Fundamental diagrams of the ASEP on a ring of $L = 500$ sites for all five update schemes and $q = 1, 0.5, 0.2$. Markers show the measured current, averaged over 2000 steps after 1000 burn-in steps and over 8 independent replicas (error bars of $\pm 1$ standard error of the mean, mostly smaller than the markers). Lines show the exact results of Theorems 1.1 and 1.2. Shuffle update has no closed formula. The bottom right panel compares all schemes at $q = 0.5$." %}

Every scheme with an exact result sits on its own curve, to within the error bars. The bottom-right panel shows how much the scheme matters. At $q = 0.5$ backward sequential carries nearly 40% more cars than random sequential at the best density, and shuffle update, which has no formula, lands in between.

<span id="rem-1-2"></span>**Remark 1.2.** Backward sequential update at $q = 1$ does something unexpected. [Theorem 1.2](#thm-1-2) predicts $J = \rho$ (everybody moves every step, because whole platoons move as blocks), but the simulation follows this line only up to $\rho = 1/2$ and then stays flat at exactly $J = 1/2$. The likely culprit is the seam. On a ring the backward sweep has to start somewhere, here at the car nearest site $L$, and the leader of that car, just past site $1$, is the very last car to be updated. So the platoon that straddles the seam cannot move as a block, whereas [Theorem 1.2](#thm-1-2) is about an infinitely long road, which has no seam at all. We have not worked out why the cap is exactly $1/2$, so we leave it as a puzzle for you.

---

## Open Roads and Phase Transitions

Real roads have an on-ramp and an off-ramp. So we cut the ring open and let cars enter at the left and leave at the right.

<div class="box-definition" markdown="1" id="def-1-4">

**Definition 1.4.** On an **open road** of $L$ sites, cars move by the rule of [Definition 1.1](#def-1-1), but there is no site after site $L$. In addition, every update deals with the two ends of the road.

1. **Entry.** If site $1$ is empty, a car enters it with probability $\alpha$ (the **entry rate**).
2. **Exit.** If site $L$ holds a car, it leaves the road with probability $\beta$ (the **exit rate**).

</div>

In the code the entry is one more "agent" in the list of updates, and a car on the last site either leaves or waits there at rest.

```julia
# a car appears at rest on site 1 with probability α, if the site is free
@inline function _try_entry!(road, entered, r, α, u, measure)
    if road[1, r] == EMPTY && u < α
        road[1, r] = Int8(0)
        measure && (entered[r] += 1)
    end
    return nothing
end

# inside _update_car!, the last site of an open road
if !periodic && i == L
    if u_exit < β
        road[i, r] = EMPTY             # the car leaves
        measure && (exited[r] += 1)
    else
        road[i, r] = Int8(0)           # it waits at rest
    end
    return nothing
end
```

In the random sequential scheme the entry is simply an extra "site" that can be picked, so each step makes $L + 1$ picks. Now the density is no longer fixed. It settles to whatever value the tug of war between entry, exit and the road itself allows, and it can vary along the road. The **density profile** $\langle \eta_i \rangle$ is the average occupation of site $i$ over time. The code counts, for every site, the measured steps in which it was occupied, and the current on an open road also counts the cars that enter and leave, averaged over all $L + 1$ bonds.

```julia
density_profile(b::RoadBatch) = to_host(b.occupancy) ./ b.tmeas

# the open-road branch of current(b)
return (moved .+ to_host(b.entered) .+ to_host(b.exited)) ./ ((Float64(b.L) + 1) * b.tmeas)
```

For random sequential update this problem was solved exactly by Derrida, Evans, Hakim and Pasquier<d-cite key="derrida1993exact,blythe2007nonequilibrium"></d-cite>, and the answer is a genuine **phase diagram**, with sharp transitions between different kinds of behaviour, just like water and ice.

<div class="box-theorem" markdown="1" id="thm-1-3">

**Theorem 1.3.** For the ASEP on an open road with random sequential update, put $a := \alpha / q$ and $b := \beta / q$. As $L \to \infty$, the density in the bulk of the road (away from its ends) and the current are given by the table below.

| Phase                    | Condition                     | Bulk density | Current $J$   |
| ------------------------ | ----------------------------- | ------------ | ------------- |
| **Low density** (LD)     | $a \lt 1/2$ and $a \lt b$     | $a$          | $q a (1 - a)$ |
| **High density** (HD)    | $b \lt 1/2$ and $b \lt a$     | $1 - b$      | $q b (1 - b)$ |
| **Maximal current** (MC) | $a \geq 1/2$ and $b \geq 1/2$ | $1/2$        | $q / 4$       |

On the line $a = b \lt 1/2$ the low- and high-density phases **coexist**.

</div>

The proof uses the _matrix-product method_, which is well beyond this page<d-footnote>The original solution works in continuous time, with every move happening at a constant rate. Random sequential update is that continuous-time process watched at random moments, so the two have the same stationary state. Dividing all rates by $q$ turns our $\alpha$, $\beta$ and $q$ into the paper's $\alpha/q$, $\beta/q$ and $1$, which is where $a$ and $b$ come from. Blythe and Evans give a very readable account of the method.</d-footnote>. The physics, though, is easy to read off. In the **low-density** phase the bottleneck is the on-ramp, since cars cannot get in fast enough and the road stays sparsely filled. In the **high-density** phase the bottleneck is the off-ramp, so cars cannot get out fast enough, a queue backs up and the road fills. In the **maximal-current** phase both ramps are generous and the road itself is the bottleneck. It then carries $q/4$, the largest value of $q\rho(1 - \rho)$, which is the most a road can ever carry with this update.

The table turns into a small function, which the figures below use for their dashed lines and phase boundaries.

```julia
function asep_open_phase(α, β, q)
    a, b = α / q, β / q
    if a >= 0.5 && b >= 0.5
        return (phase=:MC, density=0.5, current=q / 4)
    elseif a < b
        return (phase=:LD, density=a, current=q * a * (1 - a))
    elseif b < a
        return (phase=:HD, density=1 - b, current=q * b * (1 - b))
    else
        return (phase=:coexistence, density=0.5, current=q * a * (1 - a))
    end
end
```

The [profile script](https://github.com/songofphysics/MLab/blob/main/traffic_forecast/scripts/asep_open_profiles.jl) puts all nine pairs of $\alpha$ and $\beta$ into one batch, so a single run gives every panel of the next figure.

```julia
bounds = [Open(a, bt) for bt in opt.beta for a in opt.alpha]
b = RoadBatch(opt.L; model=ASEP(opt.q), boundary=bounds, density=opt.density, replicas=opt.replicas, seed=opt.seed, device)
run!(b, opt.steps, scheme; burnin=opt.burnin)
prof = summarize(b, density_profile(b))
J = summarize(b, current(b))
```

{% include figure.liquid path="assets/img/projects/traffic_forecast/asep_open_profiles_random_sequential.png" class="img-fluid" zoomable=true caption="Density profiles $\langle \eta_i \rangle$ on an open road of $L = 100$ sites with random sequential update and $q = 0.95$, for entry rates $\alpha = 0.1, 0.4, 1$ (columns) and exit rates $\beta = 0.1, 0.6, 1$ (rows). Each profile is averaged over 9000 steps after 1000 burn-in steps and over 16 replicas (the band is $\pm 1$ standard error). Dashed lines show the exact bulk density of Theorem 1.3, and the measured current $J$ is printed in each panel." %}

<span id="eg-1-2"></span>**Example 1.2.** Let us check a few panels against [Theorem 1.3](#thm-1-3), with $q = 0.95$.

- For $\alpha = 0.4$ and $\beta = 0.6$ we have $a = 0.4/0.95 \approx 0.421$ and $b \approx 0.632$, so we are in the low-density phase. The theorem predicts a bulk density of $0.421$ and a current of $0.95 \times 0.421 \times 0.579 \approx 0.232$, and the simulation gives $J = 0.232$.
- For $\alpha = 0.4$ and $\beta = 0.1$ the smaller one is $b \approx 0.105$, so we are in the high-density phase, with bulk density $1 - 0.105 = 0.895$ and current $0.95 \times 0.105 \times 0.895 \approx 0.090$. The simulation gives $J = 0.090$.
- For $\alpha = \beta = 1$ we have maximal current, $J = q/4 \approx 0.238$. The simulation gives $0.241$, slightly more, because a road of 100 sites is not infinitely long and the theorem is a statement about $L \to \infty$.
- For $\alpha = \beta = 0.1$ we sit on the coexistence line. The profile is neither low nor high but a ramp between the two. A **domain wall** separating a sparse stretch from a queue wanders back and forth along the road, and averaging over its position smears it into the ramp. That is also why the error band is so wide in this panel.

Notice the tails at the ends of the road too. Near the exit in the maximal-current phase, for example, the density dips, because a car about to leave has no car ahead of it.

To see the phase transitions themselves, we scan the whole square of $\alpha$ and $\beta$, which is 1600 open roads (times the replicas) in one [batch](https://github.com/songofphysics/MLab/blob/main/traffic_forecast/scripts/asep_open_phase_diagram.jl).

```julia
rates = collect(opt.step:opt.step:1.0 + 1e-9)
n = length(rates)
bounds = [Open(a, bt) for bt in rates for a in rates]          # α varies fastest
b = RoadBatch(opt.L; model=ASEP(opt.q), boundary=bounds, density=opt.density, replicas=opt.replicas, seed=opt.seed, device)
run!(b, opt.steps, scheme; burnin=opt.burnin)

grid(v) = reshape(v, n, n)                                     # [α index, β index]
ρ = grid(summarize(b, mean_density(b)).mean)
J = grid(summarize(b, current(b)).mean)
prof = summarize(b, density_profile(b)).mean
Δρ = grid(prof[1, :] .- prof[end, :])
```

{% include figure.liquid path="assets/img/projects/traffic_forecast/asep_open_phase_diagram_random_sequential.png" class="img-fluid" zoomable=true caption="Phase diagram of the open ASEP with random sequential update, $q = 0.75$, $L = 100$, on a $40 \times 40$ grid of $(\alpha, \beta)$, each point averaged over 5000 steps after 2000 burn-in steps and 4 replicas. The panels show the mean density (left), the current (middle) and the difference $\Delta\rho = \langle \eta_1 \rangle - \langle \eta_L \rangle$ between the first and last site (right). Lines mark the exact phase boundaries of Theorem 1.3, which meet at $\alpha = \beta = q/2 = 0.375$." %}

The density map shows the jump between the low- and high-density phases across the diagonal, which is the first-order transition<d-footnote>A transition is <strong>first order</strong> when the quantity that tells the phases apart (here the bulk density) jumps across the boundary, like the density of water at its boiling point. Across the boundaries of the maximal-current phase the density changes continuously instead.</d-footnote>. The current map is flat throughout the maximal-current phase, because nothing at the ends can push more cars through a road that is already working at full capacity. The simulated maps follow the exact boundaries closely, even for a road of only 100 sites.

---

## Cars That Speed Up

ASEP cars have only two speeds, moving and not moving. Real cars accelerate, cruise and brake. In 1992 Kai Nagel and Michael Schreckenberg wrote down the simplest model that has all three<d-cite key="nagel1992cellular"></d-cite>.

<div class="box-definition" markdown="1" id="def-1-5">

**Definition 1.5.** In the **Nagel–Schreckenberg model** (NaSch) every car $k$ has a position $x_k$ and an integer velocity $v_k \in \lbrace 0, 1, \dots, v_{\max} \rbrace$. Let $d_k$ be the **gap** of car $k$, the number of empty sites between it and the car ahead. In each time step every car goes through four rules, all cars in parallel.

1. **Accelerate.** $v_k \gets \min(v_k + 1, v_{\max})$.
2. **Brake.** $v_k \gets \min(v_k, d_k)$, so that it cannot hit the car ahead.
3. **Dawdle.** With probability $p$, $v_k \gets \max(v_k - 1, 0)$.
4. **Move.** $x_k \gets x_k + v_k$.

</div>

Each rule has a plain meaning. Drivers want to go faster, up to the speed limit $v_{\max}$, they keep a safe distance, and every now and then, with probability $p$, they dawdle. Maybe they look at their phone, maybe they overreact when braking, or maybe they are just slow to put their foot down. The **dawdling probability** $p$ is the only randomness in the model, and without it there would be no spontaneous jams at all.

Rules 1 to 3 take only a few lines. First the gap, which never needs to look more than $v_{\max}$ sites ahead, and then the new velocity. Rule 4 is the `j = i + vnew` that we already met in the update functions.

```julia
@inline function _gap(road, i, r, vmax::Int32, L::Int32, periodic::Bool)
    look = periodic ? min(vmax, L - Int32(1)) : min(vmax, L - i % Int32)
    for d in Int32(1):look
        j = i + d
        j > L && (j -= L)
        road[j, r] != EMPTY && return d - Int32(1)
    end
    return look
end

# accelerate, brake to the gap, dawdle with probability p (p0 for a car that was at rest)
@inline function _new_velocity(v::Int32, gap::Int32, vmax::Int32, p::Float32, p0::Float32, u::Float32)
    vnew = min(v + Int32(1), vmax, gap)
    if u < (v == Int32(0) ? p0 : p)
        vnew = max(vnew - Int32(1), Int32(0))
    end
    return vnew
end
```

For now $p_0 = p$, and the second probability only starts to matter in the [section on slow starters](#slow-to-start-drivers). The NaSch model really is a generalisation of the ASEP, which is why one program can simulate both.

<div class="box-theorem" markdown="1" id="thm-1-4">

**Theorem 1.4.** The NaSch model with $v_{\max} = 1$ and dawdling probability $p$ is the ASEP with hopping probability $q = 1 - p$, for any update scheme.

</div>

{% details Proof %}

Take a car with $v_{\max} = 1$ and any current velocity $v \in \lbrace 0, 1 \rbrace$. Acceleration gives $\min(v + 1, 1) = 1$. Braking gives $\min(1, d)$, which is $1$ if the site ahead is empty ($d \geq 1$) and $0$ if it is occupied ($d = 0$). Dawdling then sets a velocity of $1$ to $0$ with probability $p$, and leaves $0$ at $0$. Finally the car moves by its velocity.

So the car moves one site exactly when the site ahead is empty and it does not dawdle, which happens with probability $1 - p$, and otherwise it stays. Its old velocity played no role. This is the rule of [Definition 1.1](#def-1-1) with $q = 1 - p$. Since the rule for a single update is the same, it is the same for any order of updates. $\blacksquare$

{% enddetails %}

That is literally how the [code](https://github.com/songofphysics/MLab/blob/main/traffic_forecast/src/models.jl) defines the ASEP, so every ASEP figure above came out of the NaSch engine with $v_{\max} = 1$.

```julia
ASEP(q::Real) = NaSch(1, 1 - q, 1 - q)        # vmax = 1, p = p0 = 1 - q
```

Now let us switch on $v_{\max} = 5$. The [space-time script](https://github.com/songofphysics/MLab/blob/main/traffic_forecast/scripts/nasch_spacetime.jl) is the same as for the ASEP, with a list of NaSch models in place of the ASEP ones.

```julia
models = [isvdr ? VDR(; vmax, p, p0=opt.p0) : NaSch(; vmax, p) for p in opt.p]
b = RoadBatch(opt.L; model=models, density=opt.density, seed=opt.seed, device, init=Symbol(opt.init))
frames = run!(b, opt.steps, scheme; burnin=opt.burnin, record=true)
```

{% include figure.liquid path="assets/img/projects/traffic_forecast/nasch_spacetime.png" class="img-fluid" zoomable=true caption="NaSch model with $v_{\max} = 5$ on a ring of $L = 100$ sites with parallel update, for dawdling probabilities $p = 0.2, 0.5, 0.8$ (rows) and densities $\rho = 0.2, 0.5, 0.8$ (columns). Cars start evenly spaced and at rest, and the first 80 steps are shown. Empty sites are white, and the colour of a car shows its velocity, from dark (at rest) to light ($v = 5$)." %}

Fast cars leave sparse, shallow tracks and stopped cars form dark vertical blocks. Unlike the ASEP, NaSch traffic forms solid, long-lived jams even at low density and low $p$ (top-left panel). A single dawdling driver makes the car behind brake, which makes the next car brake harder, and the disturbance grows into a queue that survives long after whoever caused it has driven off. These **phantom jams** are the darker diagonal bands drifting backwards, against the traffic.

### The fundamental diagram

Before measuring anything, here is a bound that every NaSch fundamental diagram has to respect.

<div class="box-theorem" markdown="1" id="thm-1-5">

**Theorem 1.5.** For the NaSch model on a ring with parallel update, for any $p$ and in every single time step,

$$J \leq \min\big(v_{\max} \rho,\ 1 - \rho\big).$$

</div>

{% details Proof %}

We bound the total distance travelled in one step in two ways, and then divide by $L$ ([Definition 1.2](#def-1-2)).

Let car $k$ have gap $d_k$ at the start of the step. In the parallel update its new velocity is at most $d_k$ (braking), and dawdling can only lower it. Going once around the ring, the $N$ gaps and the $N$ cars fill all $L$ sites, so $\sum_k d_k = L - N$. Hence the total distance travelled is

$$\sum_k v_k \leq \sum_k d_k = L - N.$$

Also $v_k \leq v_{\max}$ for each of the $N$ cars, so $\sum_k v_k \leq N v_{\max}$.

Dividing both bounds by $L$ gives $J \leq \min(v_{\max} \rho, 1 - \rho)$ for that step, and averaging over steps keeps the bound. $\blacksquare$

{% enddetails %}

The two pieces have a clear meaning. At low density no car can beat the speed limit, so $J \leq v_{\max}\rho$, and we call this **free flow**. At high density the cars are limited by the space in front of them, so $J \leq 1 - \rho$, and we call this **congested flow**. Without dawdling ($p = 0$) the model reaches the bound exactly once it has settled down<d-cite key="chowdhury2000statistical"></d-cite>, and the two lines meet at the density $\rho = 1/(v_{\max} + 1)$ that gives the best flow. The [measurement](https://github.com/songofphysics/MLab/blob/main/traffic_forecast/scripts/nasch_fundamental_diagram.jl) works just like the one for the ASEP, and it draws the $p = 0$ result as a reference. With the script's defaults filled in, it reads as follows.

```julia
J_deterministic_nasch(ρ, vmax) = min(vmax * ρ, 1 - ρ)

models = [NaSch(vmax=5, p=p) for p in (0.2, 0.5, 0.8)]        # VDR(vmax=7, p=p, p0=0.8) for the right panel
b = RoadBatch(500; model=models, density=ρs, replicas=8, seed=1, device)
run!(b, 2000, Parallel(); burnin=2000)
s = summarize(b, current(b))
```

{% include figure.liquid path="assets/img/projects/traffic_forecast/nasch_vdr_fundamental_diagrams.png" class="img-fluid" zoomable=true caption="Fundamental diagrams of the NaSch model ($v_{\max} = 5$, left) and the VDR model ($v_{\max} = 7$, $p_0 = 0.8$, right) on a ring of $L = 500$ sites with parallel update, for $p = 0.2, 0.5, 0.8$. Markers show the measured current, averaged over 2000 steps after 2000 burn-in steps and over 8 replicas ($\pm 1$ standard error). The dashed line is the exact $p = 0$ result $\min(v_{\max}\rho, 1 - \rho)$ of Theorem 1.5." %}

The left panel has the familiar shape of real traffic data, a steep free-flow branch on the left and a long congested branch on the right. Dawdling costs a lot. The best current falls from about $0.56$ at $p = 0.2$ to about $0.34$ at $p = 0.5$ and $0.17$ at $p = 0.8$, and the best density moves to lower values. So the more the drivers dither, the fewer cars get through, which is just what we would expect.

---

## How Fast Does a Jam Travel?

Jams in the NaSch model move backwards. Cars leave a jam at its front and join it at the back, so the jam itself drifts upstream even though every car in it is moving forwards (or standing still). Real motorway jams do the same. So here is a test of the model. Can we choose $p$ so that the jams move at a realistic speed?

First, the case we can do by hand.

<span id="eg-1-3"></span>**Example 1.3.** Take $p = 0$ and a jam of cars standing bumper to bumper, with free road in front of the first car. In the first step the front car accelerates to $1$ and moves off. The second car looked at the configuration from the start of the step, saw a gap of $0$, and stays. In the next step it sees a gap of at least $1$ and moves off, while the third car still sees a gap of $0$. And so on, with each car leaving one step after the car in front of it. The front of the jam, the first stopped car, therefore moves back by exactly one site per step. Without dawdling, jams travel at $c = -1$ site per step.

With dawdling, drivers at the front of the jam sometimes hesitate before pulling away, so the jam dissolves more slowly and moves back more slowly. To measure its speed we mark every stopped car in a space-time diagram and ask how far, on average, a stopped car at time $t$ is from a stopped car at time $t + \tau$. If jams move with speed $c$, this distance peaks at $c\tau$. In symbols, with $s(x, t) = 1$ for a stopped car on site $x$ at time $t$ and $0$ otherwise, we look for the peak of

$$C(\Delta x) = \langle s(x, t)\, s(x + \Delta x, t + \tau) \rangle - \langle s \rangle^2$$

over $\Delta x = -\tau, \dots, 0$, since a jam can move back by at most one site per step. The program does this for every replica separately, so we also get an error bar.

```julia
stopped = view(frames, :, r, :) .== Int8(0)        # (L, T) Bool
m = mean(stopped)
for (k, dx) in enumerate(-lag:0)
    acc = 0
    @inbounds for t in 1:T-lag, x in 1:L
        acc += stopped[x, t] & stopped[mod1(x + dx, L), t + lag]
    end
    C[k] = acc / (L * (T - lag)) - m^2
end
```

The highest point of $C$ sits on a whole number of sites, which is too coarse for a speed like $-0.4$. So a parabola through the highest point and its two neighbours finds the peak between lattice sites, and dividing by $\tau$ gives the speed in sites per step.

```julia
k = argmax(C)
shift = Float64(k - 1 - lag)                    # Δx of the best lattice point
if 1 < k < length(C)                            # parabola through k-1, k, k+1
    denom = C[k-1] - 2C[k] + C[k+1]
    denom < 0 && (shift += 0.5 * (C[k-1] - C[k+1]) / denom)
end
v[r] = shift / lag
```

(Both pieces live in [`src/analysis.jl`](https://github.com/songofphysics/MLab/blob/main/traffic_forecast/src/analysis.jl).) The [script](https://github.com/songofphysics/MLab/blob/main/traffic_forecast/scripts/jam_velocity.jl) lets every road settle for a long burn-in, records 600 steps and measures the jam speed on each road.

```julia
models = [NaSch(vmax=vm, p=p) for vm in opt.vmax for p in ps]
b = RoadBatch(opt.L; model=models, density=opt.density, replicas=opt.replicas, seed=opt.seed, device)
run!(b, 1; burnin=opt.burnin)                   # reach the stationary state
frames = run!(b, opt.steps; record=true)
c = summarize(b, jam_velocity(frames; lag=opt.lag))
```

Now we need physical units. We take a site to be $\ell = 10$ m long, the speed limit to be $50$ m/s<d-footnote>That is 180 km/h. Fine on some stretches of a German <em>Autobahn</em>, somewhat optimistic everywhere else. The original NaSch paper used shorter sites and a lower speed limit.</d-footnote> and the target jam speed to be $-4$ m/s<d-cite key="srinivasan2023agent"></d-cite>.

<span id="eg-1-4"></span>**Example 1.4.** We use $v_{\max} = 5$, the value in all of our NaSch simulations. A car at the speed limit covers $5$ sites, or $50$ m, per step, so one time step is $50 \text{ m} / (50 \text{ m/s}) = 1$ s<d-footnote>With $v_{\max} = 10$ instead, a car at the limit would cover $100$ m per step, so a step would last $2$ s and one site per step would be $5$ m/s. Then $-4$ m/s is $-0.8$ sites per step, which the left panel below reaches at $p \approx 0.14$. Which of the two is right depends only on which $v_{\max}$ we simulate, and on this page that is $5$.</d-footnote>, and one site per step is $10$ m/s. The target $-4$ m/s is therefore $c = -0.4$ sites per step. The measured jam speeds are $c \approx -0.419$ at $p = 0.45$ and $c \approx -0.380$ at $p = 0.5$, and interpolating between them gives

$$p \approx 0.47.$$

The conversion and the interpolation are two small functions in the same script.

```julia
to_ms(vm) = opt.speed_limit / vm                # (m/s) per (site/step)

function crossing(x, y, y0)                     # the p at which the jam speed y crosses the target y0
    for k in 1:length(x)-1
        (y[k] - y0) * (y[k+1] - y0) <= 0 && return x[k] + (y0 - y[k]) * (x[k+1] - x[k]) / (y[k+1] - y[k])
    end
    return NaN
end
```

{% include figure.liquid path="assets/img/projects/traffic_forecast/jam_velocity.png" class="img-fluid" zoomable=true caption="Measured jam speed of the NaSch model against the dawdling probability $p$, on a ring of $L = 1000$ sites at density $\rho = 0.3$ with parallel update (600 recorded steps after 3000 burn-in steps, 8 replicas, $\pm 1$ standard error). The left panel is in sites per step. The right panel is in m/s with $\ell = 10$ m and a speed limit of $50$ m/s, so one step is 1 s for $v_{\max} = 5$ and 2 s for $v_{\max} = 10$. Dotted lines mark the $p$ at which the jam speed is $-4$ m/s." %}

<span id="rem-1-3"></span>**Remark 1.3.** The left panel holds a small surprise. In sites per step, the jam speed does not depend on $v_{\max}$ at all, only on $p$. That makes sense after [Example 1.3](#eg-1-3). A jam moves back by however long it takes the car at its front to pull away, and pulling away from rest is a matter of the first one or two accelerations, long before the speed limit comes into play. The speed limit only enters when we convert to m/s, through the length of a time step.

So a realistic jam speed needs drivers who dawdle almost half the time. That sounds like a lot, but remember that $p$ lumps together every reason a driver might be a little slow, and that a site of $10$ m and a step of $1$ s are very coarse.

---

## Slow-to-Start Drivers

The NaSch jams in the space-time diagrams are fairly short-lived. Real jams are stubborn, partly because drivers who have come to a stop are slow to get going again. The **velocity-dependent randomisation** (VDR) model builds that in<d-cite key="barlovic1998metastable"></d-cite>.

<div class="box-definition" markdown="1" id="def-1-6">

**Definition 1.6.** The **VDR model** is the NaSch model of [Definition 1.5](#def-1-5), except that in the dawdling step a car that was at rest at the start of the step dawdles with probability $p_0$, and a moving car with probability $p$. The interesting case is $p_0 \gt p$, so that stopped cars are **slow to start**.

</div>

This is the `p0` in `_new_velocity` from the [previous section](#cars-that-speed-up), where `u < (v == Int32(0) ? p0 : p)` picks the dawdling probability according to whether the car was at rest. So VDR needs no new code at all, only a different set of parameters.

```julia
VDR(; vmax::Integer=5, p::Real=0.2, p0::Real=0.8) = NaSch(vmax, p, p0)
```

We use $v_{\max} = 7$ and $p_0 = 0.8$.

{% include figure.liquid path="assets/img/projects/traffic_forecast/vdr_spacetime.png" class="img-fluid" zoomable=true caption="VDR model with $v_{\max} = 7$ and $p_0 = 0.8$ on a ring of $L = 100$ sites with parallel update, for $p = 0.2, 0.5, 0.8$ (rows) and $\rho = 0.2, 0.5, 0.8$ (columns). Cars start evenly spaced and at rest, and the first 80 steps are shown. The colour shows the velocity, from dark (at rest) to light ($v = 7$)." %}

The jams are now large, compact blocks, and they last. Inside a jam everybody is at rest and dawdles with the high probability $p_0$, so a jam leaks cars only slowly at its front, whatever the value of $p$. The jams also seem to travel at about the same speed for every $\rho$ and $p$. That fits the picture, since the speed of a jam is set by how fast cars leave its front, and that is controlled by $p_0$.

<span id="rem-1-4"></span>**Remark 1.4.** The bottom rows of the VDR and NaSch space-time diagrams look the same, and that is no accident. At $p = 0.8$ we have $p = p_0$, so VDR _is_ the NaSch model, and both runs use the same random numbers. The only difference left is $v_{\max} = 7$ against $5$, and with so much dawdling the cars hardly ever get fast enough for that to matter in 80 steps.

The right panel of the [fundamental diagrams](#the-fundamental-diagram) shows what slow starts do. The congested branch hardly depends on $p$ any more, because it is controlled by how fast cars leave jams, and that is set by $p_0$. The free-flow branch still reaches a high peak for $p = 0.2$ and $0.5$ (about $0.27$ and $0.26$ at $\rho = 0.04$), but then the current drops sharply onto the congested branch. So the peak current barely depends on $p$ for these two values, while at $p = 0.8 = p_0$ the model is plain NaSch again and peaks at only about $0.14$. The big error bar at $\rho = 0.06$ and $p = 0.5$ is a sign of **metastability**. In this range of densities free flow and jammed flow can both survive for a long time, and different replicas ended up in different states. Barlović, Santen, Schadschneider and Schreckenberg showed that slow-to-start rules produce exactly this kind of metastable high-flow state and hysteresis<d-cite key="barlovic1998metastable"></d-cite>, which real traffic shows too.

---

## Running It on a GPU

The code<d-cite key="srinivasan2026trafficforecast"></d-cite> is a small Julia package with one simulation engine for every model, boundary and update scheme, and one script for each figure on this page. It runs on the CPU, or on an NVIDIA GPU when there is one, and three ideas make that work.

**Many roads at once.** A GPU has thousands of cores, and one road of 100 sites cannot keep them busy. So the program simulates a whole batch of independent roads together, one column of a matrix per road and one row per site, as we saw right after [Definition 1.1](#def-1-1). Every density, every parameter value and every replica of a fundamental diagram is a separate column, and one kernel launch advances all of them by one time step. Each site stores a single byte, so even ten million sites fit comfortably into the 4 GB of a laptop GPU.

**One thread per site, for parallel update.** The parallel kernel from the [update schemes](#the-schemes-in-code) reads the old road and writes into a fresh copy, so the order in which threads run does not matter. That maps straight onto a GPU. The `@kernel` macro of [KernelAbstractions.jl](https://github.com/JuliaGPU/KernelAbstractions.jl) turns the function into one thread for every site of every road, `@index(Global, NTuple)` tells each thread which site and road it owns, and the very same code compiles for the CPU too. The sequential schemes are serial within one road by definition, so they get one thread per road, and the parallelism comes from running many roads.

**Random numbers without a shared generator.** Threads on a GPU cannot share one random number generator. Instead, every random number is a _hash_ of a few integers, namely the seed, the road, the time step and the site, which is called a **counter-based** generator. The hash is the SplitMix64 mixing function, and the top 24 bits of the result make a uniform `Float32`.

```julia
@inline function mix64(z::UInt64)
    z = (z ⊻ (z >> 30)) * 0xbf58476d1ce4e5b9
    z = (z ⊻ (z >> 27)) * 0x94d049bb133111eb
    return z ⊻ (z >> 31)
end

@inline counter(t, slot) = (UInt64(t) << 32) | UInt64(slot)    # time step and slot in one number

@inline function rand_bits(seed::UInt64, stream, ctr::UInt64)
    h = mix64(seed + UInt64(stream) * GOLDEN)                   # one stream per road
    return mix64(h ⊻ (ctr * 0xd1b54a32d192ed03 + GOLDEN))
end

@inline rand_uniform(seed::UInt64, stream, ctr::UInt64) = Float32(rand_bits(seed, stream, ctr) >> 40) * 5.9604645f-8  # 2^-24
```

Because the random number for car $i$ at time $t$ depends only on those integers, and not on which thread asks for it, the CPU and the GPU produce **bit-for-bit identical** trajectories for the same seed (see [`src/rng.jl`](https://github.com/songofphysics/MLab/blob/main/traffic_forecast/src/rng.jl)). The test suite checks this for every scheme and boundary, along with the exact results of [Theorems 1.1](#thm-1-1) to [1.5](#thm-1-5).

How much faster is the GPU? On a laptop with an Intel Core i5-8300H (8 threads) and an NVIDIA GeForce GTX 1050 we get the following.

| Workload                      | Roads $\times$ sites | CPU (site updates/s) | GPU (site updates/s) | GPU speed-up |
| ----------------------------- | -------------------- | -------------------- | -------------------- | ------------ |
| parallel NaSch, ring          | $16 \times 1000$     | $2.9 \times 10^8$    | $5.0 \times 10^7$    | $0.2\times$  |
| parallel NaSch, ring          | $256 \times 1000$    | $3.0 \times 10^8$    | $8.7 \times 10^8$    | $2.9\times$  |
| parallel NaSch, ring          | $4096 \times 1000$   | $3.8 \times 10^8$    | $1.2 \times 10^9$    | $3.1\times$  |
| random sequential NaSch, ring | $4096 \times 1000$   | $1.7 \times 10^8$    | $3.2 \times 10^8$    | $1.9\times$  |
| random sequential ASEP, open  | $4096 \times 1000$   | $1.8 \times 10^8$    | $3.3 \times 10^8$    | $1.8\times$  |

For small batches the GPU is _slower_, because launching a kernel has a fixed cost that a few thousand sites cannot pay back. So the `--device auto` setting only uses the GPU for batches of at least about a quarter of a million site updates per step.

```julia
function select_device(device=:auto; work::Integer=0, threshold::Integer=2^18)
    d = Symbol(lowercase(string(device)))
    if d === :cpu
        return :cpu
    elseif d === :gpu
        gpu_available() || error("--device gpu was requested, but no functional GPU was found. " *
                                 "Load CUDA first (`using CUDA`) and check `CUDA.functional()`.")
        return :gpu
    elseif d === :auto
        return (gpu_available() && work >= threshold) ? :gpu : :cpu
    end
end
```

Every figure on this page takes under a minute on the CPU, so the GPU really matters only for larger roads and finer parameter scans. To run everything yourself, `bash setup.sh` installs Julia and the packages, and `bash run.sh figures` makes every figure. The [README](https://github.com/songofphysics/MLab/tree/main/traffic_forecast) has the details.

---

## Final Remarks

We started with the crudest caricature of traffic imaginable, cars as particles hopping along a line of boxes, and it still had a lot to say. The ASEP showed that the order in which we update the cars is part of the physics, and that the popular mean-field current is exact only for one particular choice. Opening the road produced genuine phase transitions, controlled by nothing more than how easily cars get on and off. Adding acceleration and a little dawdling gave the Nagel–Schreckenberg model, with phantom jams that drift backwards at a speed set by the dawdling alone, and slow-to-start drivers made those jams stubborn and the traffic metastable.

There is also a lesson about method hiding in here. Every exact result on this page doubles as a test of the code, and a model with a known answer is the best test a program can ever have. So, once a simulation agrees with every exact result we can throw at it, how far should we trust it where no exact result exists?

---

## Further Reading

The models on this page are the entry point to a large literature, much of it from the traffic group at Cologne. These are good places to continue.

- Andreas Schadschneider, Debashish Chowdhury and Katsuhiro Nishinari, _Stochastic Transport in Complex Systems: From Molecules to Vehicles_, 1st edition<d-cite key="schadschneider2010stochastic"></d-cite>. A textbook that treats exclusion processes and traffic models as one subject, and follows the same ideas from motor proteins in cells all the way to cars and pedestrians.
- Debashish Chowdhury, Ludger Santen and Andreas Schadschneider, "Statistical physics of vehicular traffic and some related systems"<d-cite key="chowdhury2000statistical"></d-cite>. A long review of particle-hopping models of traffic, including the NaSch model and its variants. It is [free on arXiv](https://arxiv.org/abs/cond-mat/0007053).
- Kai Nagel and Michael Schreckenberg, "A cellular automaton model for freeway traffic"<d-cite key="nagel1992cellular"></d-cite>. The short paper that introduced the NaSch model, and worth reading just to see how little was needed.
- Nikolaus Rajewsky, Ludger Santen, Andreas Schadschneider and Michael Schreckenberg, "The asymmetric exclusion process: Comparison of update procedures"<d-cite key="rajewsky1998asymmetric"></d-cite>. The source of the exact currents in [Theorem 1.2](#thm-1-2), and a careful study of how the update scheme changes the ASEP on open roads too. It is [free on arXiv](https://arxiv.org/abs/cond-mat/9710316).
- Richard A. Blythe and Martin R. Evans, "Nonequilibrium steady states of matrix-product form: a solver's guide"<d-cite key="blythe2007nonequilibrium"></d-cite>. A guide to the matrix-product method behind [Theorem 1.3](#thm-1-3), with the open ASEP as its main example. It is more advanced than the rest of this list, and it is [free on arXiv](https://arxiv.org/abs/0706.1678).
