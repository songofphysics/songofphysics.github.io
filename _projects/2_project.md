---
layout: distill
title: Tensor Networks
description: Phase Transitions of Ising and Bilinear Biquadratic Spin Chains
img: assets/img/tensornet.png
importance: 2
category: work
related_publications: false
giscus_comments: false
date: 2023-09-27

authors:
  - name: Sangeet. S
    url: "https://songofphysics.github.io/bio/"
    affiliations:
      name: University of Cologne

bibliography: 2_project.bib

toc:
  - name: Entanglement and Matrix Product States
  - name: The Ising Chain in a Transverse Field
  - name: How DMRG Finds a Ground State
  - name: Order and the Binder Cumulant
  - name: Energy Gaps
  - name: Entanglement at the Critical Point
  - name: The Spin-1 Chain and the AKLT State
  - name: String Order and the Haldane Phase
  - name: The Critical Spin-1 Chain
  - name: Precision and the GPU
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

A chain of $L$ quantum spins is about the simplest many-body system there is, and it is already too big to write down. Each spin one-half has two states, so the chain has $2^L$ of them, and a general state needs one complex number for each. A hundred spins would need more numbers than there are atoms in the observable universe. So how does anyone compute the ground state of a hundred spins? The trick is that ground states are not general states. They are made by local interactions, and that leaves them with surprisingly little **entanglement**. A state with little entanglement can be stored as a chain of small tensors, a **matrix product state**, and the **density-matrix renormalisation group** (DMRG) is the algorithm that finds the best such chain for a given Hamiltonian<d-cite key="white1992density,schollwock2011dmrg"></d-cite>.

On this page we use DMRG to look at two quantum phase transitions. The first one happens in the Ising chain in a transverse field, where a magnet loses its order as quantum fluctuations grow. It can be solved exactly, which makes it the perfect test for the numerics. The second one happens in a chain of spin-1 particles, which hides a strange kind of order that no ordinary magnetisation can see, and which loses it at a critical point where the numbers converge painfully slowly. Along the way we measure two critical exponents and two central charges, and check almost every number against an exact result.

The models and most of the parameters follow an earlier report<d-cite key="srinivasan2023tensor,rizzi2023tensor"></d-cite>, and every figure on this page comes from a [Julia](https://julialang.org/) package built on the ITensor library<d-cite key="fishman2022itensor"></d-cite> that runs on a CPU or on an NVIDIA GPU<d-cite key="srinivasan2026tensornetworks"></d-cite>. The code that matters sits right after the idea it implements, so the page can be read as physics, as code, or both. The snippets are excerpts from the package, trimmed a little for reading, and each one links to its file.

---

## Entanglement and Matrix Product States

We start with a chain of $L$ sites, each with $d$ states ($d = 2$ for spin one-half). Cut the chain into a left part (sites $1$ to $l$) and a right part (sites $l + 1$ to $L$). Any state of the whole chain can then be written in a special form, which is nothing more than the singular value decomposition of a matrix.

<div class="box-definition" markdown="1" id="def-1-1">

**Definition 1.1.** Write the amplitudes of a normalised state $\lvert \psi \rangle$ as a matrix $C$ whose rows are labelled by the states of the left part and whose columns are labelled by the states of the right part. Its singular value decomposition $C = U S V^\dagger$ gives the **Schmidt decomposition**

$$\lvert \psi \rangle = \sum_{a=1}^{\chi} s_a \, \lvert a \rangle_{\mathrm{left}} \otimes \lvert a \rangle_{\mathrm{right}},$$

with orthonormal states on each side and **Schmidt values** $s_1 \ge s_2 \ge \dots \gt 0$ whose squares add up to one. The **entanglement entropy** of the cut is

$$S_{\mathrm{vN}}(l) = -\sum_{a} s_a^2 \ln s_a^2 .$$

</div>

The numbers $p_a = s_a^2$ are probabilities, and $S_{\mathrm{vN}}$ is their Shannon entropy. A product state has a single Schmidt value $s_1 = 1$ and no entropy at all. A state with $\chi$ equal Schmidt values has entropy $\ln \chi$. So the entropy counts, on a log scale, how many terms the state really needs across the cut.

Now we can take the state apart. Cut after site 1, keep $U$ as the tensor of site 1, and carry $S V^\dagger$ on to the rest of the chain. Then cut after site 2 and do the same, and so on to the end.

<div class="box-definition" markdown="1" id="def-1-2">

**Definition 1.2.** A **matrix product state** (MPS) writes each amplitude as a product of matrices,

$$\psi_{s_1 s_2 \cdots s_L} = A^{s_1}_{[1]} A^{s_2}_{[2]} \cdots A^{s_L}_{[L]},$$

where $A^s_{[i]}$ is a $\chi_{i-1} \times \chi_i$ matrix for each state $s$ of site $i$, and $\chi_0 = \chi_L = 1$. The sizes $\chi_i$ are the **bond dimensions**, and their maximum $\chi$ is the bond dimension of the MPS.

</div>

The successive SVDs above give an exact MPS of any state, with $\chi_l$ equal to the number of Schmidt values of cut $l$. Keeping only the largest ones turns it into an approximation, and the weight we throw away, the sum of the squares of the dropped Schmidt values, is exactly the error in the squared norm. This is the whole idea of tensor networks. If the Schmidt values fall off fast, a small $\chi$ is enough, and the storage drops from $d^L$ numbers to about $L d \chi^2$.

The decomposition takes a dozen lines on plain arrays ([`src/random_state.jl`](https://github.com/songofphysics/MLab/blob/main/tensor_networks/src/random_state.jl)). Site 1 is the fastest index of the state vector, which is Julia's column-major order, so every reshape is free.

```julia
function mps_decomposition(c::AbstractVector, L::Integer; d::Integer=2)
    tensors = Vector{typeof(reshape(c, 1, 1, :))}(undef, L)
    schmidt = Vector{Vector{real(eltype(c))}}(undef, L - 1)
    rest = reshape(c, 1, :)                 # (χ_{l-1}, d^(L-l+1))
    χ = 1
    for l in 1:L-1
        M = reshape(rest, χ * d, :)         # (χ_{l-1}·s_l) × (s_{l+1} … s_L)
        F = svd(M)
        χnew = length(F.S)
        tensors[l] = reshape(F.U, χ, d, χnew)
        schmidt[l] = Array(F.S)
        rest = Diagonal(F.S) * F.Vt         # S V† carries the norm to the right
        χ = χnew
    end
    tensors[L] = reshape(rest, χ, d, 1)
    return (; tensors, schmidt)
end
```

So which states compress well? Certainly not random ones. A random state, with independent Gaussian amplitudes, is as entangled as a state can be, and Page worked out exactly how much<d-cite key="page1993average"></d-cite>.

<div class="box-theorem" markdown="1" id="thm-1-1">

**Theorem 1.1 (Page).** Split a system into parts with Hilbert space dimensions $m \le n$ and average over random pure states. The mean entanglement entropy is

$$\langle S_{\mathrm{vN}} \rangle = \sum_{k=n+1}^{mn} \frac{1}{k} - \frac{m - 1}{2n} \approx \ln m - \frac{m}{2n}.$$

</div>

For a cut through the middle of a chain of spins one-half, $m = n = 2^{L/2}$, and the entropy is $\frac{L}{2} \ln 2 - \frac{1}{2}$, just half a unit below the largest possible value. It grows with the number of sites on the smaller side of the cut, which is called a **volume law**. Both the random state and Page's sum are one-liners.

```julia
function random_state(L::Integer; d::Integer=2, T::Type=ComplexF64, rng=Random.default_rng())
    c = randn(rng, T, d^L)
    return c ./ norm(c)
end

function page_entropy(m::Integer, n::Integer)
    m > n && return page_entropy(n, m)
    return sum(1 / k for k in n+1:m*n) - (m - 1) / (2n)
end
```

The script [`scripts/random_state.jl`](https://github.com/songofphysics/MLab/blob/main/tensor_networks/scripts/random_state.jl) draws 50 random states for each of $L = 10$, $14$ and $18$, cuts each one into an MPS, and averages the entropy of every cut.

{% include figure.liquid path="assets/img/projects/tensor_networks/random_state_entanglement.png" class="img-fluid" zoomable=true caption="Random states of $L = 10$, $14$ and $18$ spins one-half, 50 samples each, decomposed into MPS by successive SVDs. (a) The mean entanglement entropy of every cut (markers, the error bars are smaller than the markers) against Page's formula (lines). (b) The ranked Schmidt values of the middle cut, averaged over the samples, against the Marchenko–Pastur law for large random matrices (lines). The rank is divided by the number of Schmidt values $\chi = 2^{L/2}$." %}

The entropies sit right on Page's formula. In the middle of the $L = 18$ chain the average is $5.7384$, and Page's sum gives $5.7383$. The profile is a tent, rising by about $\ln 2$ for every site we move away from the edge, which is the volume law in action. The right panel shows why such states cannot be compressed. The Schmidt values of the middle cut fall off slowly and smoothly, following the Marchenko–Pastur law for the singular values of a large random matrix, so cutting off any sizeable fraction of them throws away a sizeable fraction of the state.

Ground states of local Hamiltonians behave very differently. If the Hamiltonian is gapped, only the bonds near a cut contribute to its entanglement, so the entropy stays bounded however long the chain gets. That is an **area law**, and it is why an MPS with a modest $\chi$ describes such ground states extremely well<d-cite key="schollwock2011dmrg,orus2014practical"></d-cite>. At a critical point the entropy does grow, but only like a logarithm, which we will measure in the [section on critical entanglement](#entanglement-at-the-critical-point).

---

## The Ising Chain in a Transverse Field

Our first model is a chain of spins one-half that want to align along $z$, while a field along $x$ tries to flip them.

<div class="box-definition" markdown="1" id="def-1-3">

**Definition 1.3.** The **transverse-field Ising chain** with open ends is

$$H = -\sum_{i=1}^{L-1} S^z_i S^z_{i+1} - g \sum_{i=1}^{L} S^x_i ,$$

where $S^\alpha_i = \sigma^\alpha_i / 2$ are the spin operators of site $i$ and $g \ge 0$ is the transverse field.

</div>

At $g = 0$ there are two ground states, all spins up and all spins down, and the chain is a perfect magnet. For very large $g$ the field wins, every spin points along $x$, and the magnetisation along $z$ is zero. Somewhere in between the order must disappear. The Hamiltonian has a symmetry that makes this sharp. Flipping every spin, which is the operator $P = \prod_i \sigma^x_i$, leaves $H$ unchanged, so every eigenstate is either even or odd under it. In the ordered phase the lowest even and odd states are the two combinations of "all up" and "all down", and their energies differ only by an amount that shrinks exponentially with $L$. In the disordered phase there is a single ground state and a finite gap above it.

This chain is one of the few interacting-looking models that can be solved exactly. A Jordan–Wigner transformation turns the spins into fermions that do not interact, so the Hamiltonian becomes a sum of independent modes<d-cite key="pfeuty1970one"></d-cite>,

$$H = \sum_{k=1}^{L} \varepsilon_k \left( n_k - \tfrac{1}{2} \right),$$

where $n_k$ counts the fermions in mode $k$ and $\varepsilon_k \ge 0$ are the single-particle energies. The ground state leaves every mode empty, and the lowest excitation fills the softest mode, so the gap is the smallest $\varepsilon_k$. For a long chain the modes are

$$\varepsilon(k) = \sqrt{\tfrac{1}{4} + g^2 - g \cos k},$$

and the smallest one is $\lvert g - \tfrac{1}{2} \rvert$. So the gap closes at $g_c = 1/2$, which is the **critical point**. With spins written as $\sigma / 2$ the coupling is $1/4$ and the field is $g/2$, and the transition sits where the two are equal.

For a finite open chain the $\varepsilon_k$ are the eigenvalues of a $2L \times 2L$ matrix that couples $2L$ Majorana fermions, two per site, with the field acting inside a site and the coupling between neighbours. The package diagonalises it for any $L$ in milliseconds ([`src/exact.jl`](https://github.com/songofphysics/MLab/blob/main/tensor_networks/src/exact.jl)), and the same matrix also gives the exact entanglement entropy of every cut. Every DMRG number for the Ising chain on this page is checked against these.

```julia
function tfim_majorana_matrix(L::Integer, g::Real)
    J, h = 1 / 4, g / 2
    A = zeros(Float64, 2L, 2L)
    for j in 1:L
        A[2j-1, 2j] = 2h            # field term, Majoranas 2j-1 and 2j of site j
        A[2j, 2j-1] = -2h
        if j < L
            A[2j, 2j+1] = 2J        # bond term, between site j and site j+1
            A[2j+1, 2j] = -2J
        end
    end
    return A
end

function tfim_free_fermion(L::Integer, g::Real)
    λ = eigvals(Hermitian(im .* tfim_majorana_matrix(L, g)))   # ±ε_k
    ε = sort(abs.(λ))[1:2:end]    # each ε_k appears as +ε_k and -ε_k (also when ε_k = 0)
    return (; energy=-sum(ε) / 2, modes=ε, gap=ε[1])
end
```

For DMRG we want to use the spin-flip symmetry as well. ITensors can keep tensors block-diagonal in a conserved quantum number, which saves time and memory and lets us ask for the lowest state of one symmetry sector directly. The quantum number it offers for spins one-half is the parity of the number of down spins, which is the symmetry of flipping spins along $z$, not along $x$.

<span id="rem-1-1"></span>**Remark 1.1.** So we turn the spin axes by $90°$ before building the Hamiltonian, swapping $x$ and $z$. In the new axes

$$H = -\sum_{i=1}^{L-1} S^x_i S^x_{i+1} - g \sum_{i=1}^{L} S^z_i ,$$

which is the same operator written in another basis. Energies, gaps and entanglement do not care about the basis, and the order parameter simply becomes the magnetisation along $x$. Everywhere outside the code we keep the physical axes of [Definition 1.3](#def-1-3).

In code the Hamiltonian is an `OpSum`, a list of terms that ITensors turns into a matrix product operator, the operator version of an MPS ([`src/models.jl`](https://github.com/songofphysics/MLab/blob/main/tensor_networks/src/models.jl)). The two product states give DMRG a starting point in the even or the odd sector.

```julia
tfim_sites(L::Integer; conserve_qns::Bool=true) = siteinds("S=1/2", L; conserve_szparity=conserve_qns)

function tfim_mpo(sites, g::Real)
    L = length(sites)
    os = OpSum()
    for i in 1:L-1
        os -= 1.0, "Sx", i, "Sx", i + 1
    end
    for i in 1:L
        os -= g, "Sz", i
    end
    return MPO(os, sites)
end

function tfim_product_state(sites, parity::Symbol=:even)
    states = fill("Up", length(sites))
    parity === :odd && (states[1] = "Dn")
    return MPS(sites, states)
end

const TFIM_ORDER_OP = "Sx"
```

---

## How DMRG Finds a Ground State

The ground state is the state of lowest energy, so we could look for it by minimising $\langle \psi \vert H \vert \psi \rangle$ over all normalised MPS of bond dimension $\chi$. Doing that for all tensors at once is hopeless, but doing it for one or two neighbouring tensors at a time, with all the others held fixed, is easy. With the others fixed, the energy is a quadratic form in the entries of the tensors we are optimising, so the best choice is the lowest eigenvector of a small **effective Hamiltonian**, which an iterative eigensolver finds in a few steps. DMRG does exactly this, two sites at a time, sweeping from the left end of the chain to the right end and back<d-cite key="white1992density,schollwock2011dmrg"></d-cite>.

After each two-site step the new tensor is split back into two with an SVD. This is where the bond dimension is controlled. The SVD across the bond gives the Schmidt values of that cut, and DMRG keeps only the largest ones. It drops Schmidt values as long as the discarded weight stays below a **cutoff**, but it never keeps more than a maximum bond dimension. A small **noise** term in the first sweeps helps the algorithm out of local minima, and the sweeps stop once the energy changes by less than a tolerance. These knobs live in one settings type ([`src/dmrg.jl`](https://github.com/songofphysics/MLab/blob/main/tensor_networks/src/dmrg.jl)).

```julia
Base.@kwdef struct DMRGSettings
    maxdim::Vector{Int} = [10, 20, 50, 100, 200]      # largest χ in each sweep (the last repeats)
    cutoff::Float64 = 1e-10                         # largest discarded weight Σ s²
    noise::Vector{Float64} = [1e-6, 1e-7, 1e-8, 0.0]
    nsweeps::Int = 30
    energy_tol::Float64 = 1e-10                     # stop once the energy settles
end

function ground_state(H::MPO, ψ0::MPS, settings::DMRGSettings; ortho::Vector{MPS}=MPS[], weight::Real=1.0)
    obs = DMRGObserver(; energy_tol=settings.energy_tol, minsweeps=2)
    kw = (; nsweeps=settings.nsweeps, maxdim=settings.maxdim, cutoff=settings.cutoff,
          noise=settings.noise, observer=obs, outputlevel=0)
    E, ψ = isempty(ortho) ? dmrg(H, ψ0; kw...) : dmrg(H, ortho, ψ0; weight, kw...)
    tr = truncerrors(obs)
    return (; energy=real(E), psi=ψ, sweeps=length(energies(obs)), maxlinkdim=maxlinkdim(ψ),
            truncation=isempty(tr) ? 0.0 : last(tr))
end
```

The bond dimension grows gradually over the sweeps. The early sweeps are cheap and find the rough shape of the state, and the later ones polish it at full size. Because quantum numbers are conserved, the starting state fixes the symmetry sector, and DMRG never leaves it.

Most of our figures need ground states for many values of a parameter, such as a list of fields $g$. Neighbouring values have similar ground states, so each run can start from the previous result, a **warm start**, which usually brings the number of sweeps down from 10 to 20 to just 2 to 5. The list is split into blocks that run in parallel on separate threads, with a warm start inside each block.

```julia
function scan(build::Function, params::AbstractVector, initial::Function, settings::DMRGSettings;
              threads::Integer=Threads.nthreads(), measure::Function=r -> r)
    n = length(params)
    nblocks = threads <= 1 ? 1 : clamp(2threads, 1, n)
    blocks = [round(Int, (k - 1) * n / nblocks)+1:round(Int, k * n / nblocks) for k in 1:nblocks]
    results = Vector{Any}(undef, n)
    blas = BLAS.get_num_threads()
    nblocks > 1 && BLAS.set_num_threads(1)          # threads and BLAS would fight over the cores
    try
        Threads.@threads :dynamic for block in blocks
            ψ = initial()
            for k in block
                r = ground_state(build(params[k]), ψ, settings)
                results[k] = measure(r)
                ψ = r.psi                            # warm start for the next value
            end
        end
    finally
        BLAS.set_num_threads(blas)
    end
    return [r for r in results]
end
```

How good is it? For the Ising chain with up to 100 sites and $\chi \le 200$, every DMRG ground-state energy on this page agrees with the exact free-fermion energy to within $3 \times 10^{-8}$.

---

## Order and the Binder Cumulant

To see the order disappear we measure the magnetisation. Because the two ordered states point in opposite directions, the average magnetisation of a symmetric ground state is always zero, so we look at its square.

<div class="box-definition" markdown="1" id="def-1-4">

**Definition 1.4.** The **order parameter** of the Ising chain is the mean magnetisation

$$M_z = \frac{1}{L} \sum_{i=1}^{L} S^z_i .$$

Its **Binder cumulant** for a chain of $L$ sites is

$$U_L = 1 - \frac{\langle M_z^4 \rangle}{3 \langle M_z^2 \rangle^2}.$$

</div>

Deep in the ordered phase $M_z$ is $\pm 1/2$ with equal probability, so $\langle M_z^2 \rangle = 1/4$ and $\langle M_z^4 \rangle = 1/16$, which gives $U_L = 2/3$. Deep in the disordered phase $M_z$ is a sum of many nearly independent spins, so it is close to Gaussian, and for a Gaussian $\langle M_z^4 \rangle = 3 \langle M_z^2 \rangle^2$, which gives $U_L = 0$. So $U_L$ goes from $2/3$ to $0$ as $g$ grows, and the transition gets sharper as $L$ grows. Binder's observation was that at the critical point $U_L$ does not depend on $L$ at all<d-cite key="binder1981finite"></d-cite>, so the curves for different sizes all cross at $g_c$.

Both moments are expectation values of the operator $M_z^2$, which is a sum of $L^2$ two-site terms and still has a small MPO. The fourth moment is the norm of $M_z^2 \lvert \psi \rangle$, contracted exactly ([`src/observables.jl`](https://github.com/songofphysics/MLab/blob/main/tensor_networks/src/observables.jl)).

```julia
function magnetisation_mpo(sites, op::AbstractString)
    L = length(sites)
    os = OpSum()
    for i in 1:L, j in 1:L
        if i == j
            os += 1 / L^2, op * " * " * op, i
        else
            os += 1 / L^2, op, i, op, j
        end
    end
    return MPO(os, sites)
end

function moments(ψ::MPS, M2::MPO)
    m2 = real(inner(ψ', M2, ψ))          # ⟨ψ|M²|ψ⟩
    m4 = real(inner(M2, ψ, M2, ψ))       # ⟨M²ψ|M²ψ⟩ = ⟨M⁴⟩
    return (; M2=m2, M4=m4)
end

binder(M2::Real, M4::Real) = 1 - M4 / (3 * M2^2)
```

Close to the critical point, the only length that matters is the correlation length $\xi$, the distance over which the spins still know about each other. It diverges at $g_c$, and the way it diverges defines the first critical exponent.

<div class="box-definition" markdown="1" id="def-1-5">

**Definition 1.5.** Near the critical point the correlation length and the gap behave as

$$\xi \sim \lvert g - g_c \rvert^{-\nu}, \qquad \Delta E \sim \xi^{-z},$$

which defines the **correlation-length exponent** $\nu$ and the **dynamical exponent** $z$.

</div>

For the Ising chain we already know both. The gap $\lvert g - \tfrac{1}{2} \rvert$ closes linearly, and the free fermions have a linear dispersion near $k = 0$ at the critical point, so energy and inverse length scale the same way. That gives $\nu = 1$ and $z = 1$<d-cite key="sachdev2011quantum"></d-cite>. The point of the exercise is to get them from the numbers without knowing the answer.

In a finite chain nothing diverges, because $\xi$ cannot exceed $L$. What matters is the ratio $L / \xi$, so a dimensionless quantity such as $U_L$ can only depend on $g$ and $L$ through the combination $(g - g_c) L^{1/\nu}$. This is **finite-size scaling**,

$$U_L(g) = F\!\left( \frac{g - g_c}{g_c} \, L^{1/\nu} \right), \tag{1.1}$$

with some function $F$ that is the same for every $L$. If we plot $U_L$ against the rescaled field with the right $\nu$, all sizes fall onto one curve, a **scaling collapse**. To turn "falls onto one curve" into a number we use the measure of Bhattacharjee and Seno<d-cite key="bhattacharjee2001measure"></d-cite>. For every point of every curve, interpolate each other curve at the same rescaled field and add up the squared differences. The best exponent minimises this cost, and the error bar is the range over which the cost stays below twice its minimum ([`src/analysis.jl`](https://github.com/songofphysics/MLab/blob/main/tensor_networks/src/analysis.jl)).

```julia
function collapse_cost(curves)
    total, count = 0.0, 0
    for (i, (Xi, Yi)) in enumerate(curves), (j, (Xj, Yj)) in enumerate(curves)
        i == j && continue
        for (x, y) in zip(Xi, Yi)
            yj = _interp(Xj, Yj, x)          # the other curve at the same X, if it reaches
            yj === nothing && continue
            total += (y - yj)^2
            count += 1
        end
    end
    return count == 0 ? Inf : total / count
end

function collapse_nu(g::AbstractVector, U::AbstractMatrix, Ls::AbstractVector;
                     gc::Real=0.5, window::Real=0.03, range=(0.5, 2.0))
    keep = abs.(g .- gc) .<= window
    cost(ν) = collapse_cost([((g[keep] .- gc) ./ gc .* L^(1 / ν), U[keep, k]) for (k, L) in enumerate(Ls)])
    return best_exponent(cost, range...)    # grid search, golden section, and the error bar
end
```

The scan behind the figure ([`scripts/tfim_order.jl`](https://github.com/songofphysics/MLab/blob/main/tensor_networks/scripts/tfim_order.jl)) runs DMRG in the even sector for $L = 40$, $60$, $80$ and $100$, on a grid of fields that is finer near $g = 1/2$, and measures each ground state as it goes.

```julia
set = DMRGSettings(maxdim=[10, 20, 40, 80, 200], cutoff=1e-10, energy_tol=1e-11)
gs = sort(unique(round.([0.0:0.025:1.0; 0.44:0.0025:0.56]; digits=4)))

function order_scan(L)
    s = tfim_sites(L)
    M2op = magnetisation_mpo(s, TFIM_ORDER_OP)
    measure(r) = (m = moments(r.psi, M2op);
                  (; r.energy, m.M2, m.M4, U=binder(m.M2, m.M4)))
    return scan(g -> tfim_mpo(s, g), gs, () -> tfim_product_state(s, :even), set; measure)
end

U = hcat([[r.U for r in order_scan(L)] for L in Ls]...)
ν = collapse_nu(gs, U, Ls; window=0.03, range=(0.6, 1.6))
```

{% include figure.liquid path="assets/img/projects/tensor_networks/tfim_order.png" class="img-fluid" zoomable=true caption="Ising chain, DMRG ground states in the even sector for $L = 40$, $60$, $80$ and $100$ ($\chi \le 200$, cutoff $10^{-10}$). (a) The squared order parameter against the transverse field, with the ordered value $1/4$ dashed. (b) The Binder cumulant near the critical point $g_c = 1/2$ (dashed). (c) The scaling collapse of (b) with the fitted $\nu$, using the points with $\lvert g - g_c \rvert \le 0.03$." %}

The squared magnetisation starts at $1/4$ and drops to nearly zero around $g = 1/2$, more steeply for longer chains. The Binder cumulants tell the story much more precisely. Neighbouring sizes cross at $g = 0.4991$, $0.4996$ and $0.4997$, closing in on $g_c = 1/2$ from below as the chains grow. The collapse gives

$$\nu = 1.005 \pm 0.079,$$

in agreement with the exact $\nu = 1$, and the four curves in panel (c) are hard to tell apart.

<span id="rem-1-2"></span>**Remark 1.2.** The window of fields that enters the collapse matters more than one might think. Equation (1.1) only holds while $L / \xi$ is of order one, and for chains of 40 to 100 sites that means $\lvert g - g_c \rvert$ of a few hundredths. With a window of $0.1$ the fit is dominated by points far from the critical point, and the exponents drift. For the gap exponent of the next section, even the exact free-fermion gaps give $z \approx 0.85$ with that window, instead of $1$. So every collapse on this page uses $\lvert g - g_c \rvert \le 0.03$.

---

## Energy Gaps

The second exponent comes from the energy gap $\Delta E$ between the ground state and the first excited state. With the parity conserved this takes no extra machinery. The gap is the difference between the lowest energy of the odd sector and the lowest energy of the even sector, two ordinary ground-state runs that start from the two product states of [Remark 1.1](#rem-1-1)<d-footnote>The other common method is to look for the lowest state orthogonal to the ground state, by adding a penalty for any overlap with it. The package can do that too (the <code>ortho</code> argument of <code>ground_state</code>), and the tests check that it gives the same gap. The sector method needs no penalty weight and cannot converge to the wrong state, so the figures use it.</d-footnote>.

```julia
function sector_energies(L, parity)
    s = tfim_sites(L)
    r = scan(g -> tfim_mpo(s, g), gs, () -> tfim_product_state(s, parity), set; measure=r -> r.energy)
    return Float64.(r)
end

gap = hcat([abs.(sector_energies(L, :odd) .- sector_energies(L, :even)) for L in Ls]...)
```

From [Definition 1.5](#def-1-5), the gap scales like $\xi^{-z}$, and in a finite chain at criticality like $L^{-z}$. So the same argument as before gives

$$\Delta E_L(g) = L^{-z} \, G\!\left( \frac{g - g_c}{g_c} \, L^{1/\nu} \right), \tag{1.2}$$

and we collapse $L^z \Delta E_L$ with $\nu$ taken from the Binder cumulant. The gaps range over several orders of magnitude, so the collapse compares their logarithms, which makes small and large gaps count alike.

```julia
function collapse_z(g::AbstractVector, ΔE::AbstractMatrix, Ls::AbstractVector;
                    ν::Real=1.0, gc::Real=0.5, window::Real=0.03, range=(0.5, 2.0))
    keep = abs.(g .- gc) .<= window
    cost(z) = collapse_cost([((g[keep] .- gc) ./ gc .* L^(1 / ν), log.(ΔE[keep, k] .* L^z))
                             for (k, L) in enumerate(Ls)])
    return best_exponent(cost, range...)
end
```

{% include figure.liquid path="assets/img/projects/tensor_networks/tfim_gap.png" class="img-fluid" zoomable=true caption="Ising chain, gap between the lowest odd and even states for $L = 40$, $60$, $80$ and $100$ ($\chi \le 200$). (a) DMRG gaps (markers) against the exact free-fermion gaps (lines) on a log scale, shown where the gap exceeds $10^{-6}$. The dashed line marks $g_c = 1/2$. (b) The scaling collapse with $\nu$ from the Binder cumulant and the fitted $z$, for $\lvert g - g_c \rvert \le 0.03$." %}

In the ordered phase the gap is exponentially small and drops faster for longer chains, which is the near-degeneracy of "all up" and "all down". In the disordered phase all sizes approach the same line, $\Delta E = g - \tfrac{1}{2}$. The DMRG gaps agree with the exact ones to within $2 \times 10^{-8}$, so the markers sit exactly on the lines. The collapse gives

$$z = 0.983 \pm 0.023,$$

and the exact free-fermion gaps, put through the same fit, give the same value. So the small difference from $z = 1$ comes from the finite sizes and the fit, not from DMRG.

---

## Entanglement at the Critical Point

Away from the critical point the Ising ground state obeys the area law, and the entropy of a cut stops growing once the chain is longer than a few correlation lengths. At $g_c$ the correlation length is infinite, and the entropy keeps growing, but only logarithmically. How fast it grows is set by a single number of the field theory that describes the critical point, its **central charge** $c$, and the open-chain version of the formula is due to Calabrese and Cardy<d-cite key="calabrese2004entanglement"></d-cite>.

<div class="box-theorem" markdown="1" id="thm-1-2">

**Theorem 1.2 (Calabrese and Cardy).** For the ground state of a critical chain of $L$ sites with open ends, described by a conformal field theory with central charge $c$, the entropy of the cut after site $l$ is

$$S_{\mathrm{vN}}(l) = \frac{c}{6} \ln\!\left[ \frac{2L}{\pi} \sin \frac{\pi l}{L} \right] + \text{const},$$

up to corrections that vanish for large $l$ and $L - l$. In particular the half-chain entropy grows like $\frac{c}{6} \ln L$.

</div>

The Ising critical point has $c = 1/2$, the central charge of a free Majorana fermion. This gives two ways to measure $c$. We can take one long chain and plot the entropy of every cut against the logarithm in the theorem, often called the chord length, or we can take many chains and plot the entropy of the middle cut against $\ln L$. Either way the slope is $c/6$.

The entropy of a cut comes from one SVD. ITensors keeps the MPS in a form where the tensors to the left of a chosen site are orthonormal, and moving that orthogonality centre to site $l$ means that the SVD of the single tensor at site $l$ is already the Schmidt decomposition of cut $l$.

```julia
function schmidt_probabilities(ψ::MPS, l::Integer)
    orthogonalize!(ψ, l)
    left = l == 1 ? (siteind(ψ, 1),) : (linkind(ψ, l - 1), siteind(ψ, l))
    F = svd(ψ[l], left...)
    p = Float64.(Array(F.spec.eigs))       # eigs = singular values squared
    return sort!(p ./ sum(p); rev=true)
end

entanglement_entropy(ψ::MPS, l::Integer) = shannon(schmidt_probabilities(ψ, l))
shannon(p) = -sum(x * log(x) for x in p if x > 1e-300; init=0.0)
entanglement_profile(ψ::MPS) = [entanglement_entropy(ψ, l) for l in 1:length(ψ)-1]
```

The fits are straight lines. For the profile we skip four cuts at each end, where the long-distance formula is not yet accurate ([`src/analysis.jl`](https://github.com/songofphysics/MLab/blob/main/tensor_networks/src/analysis.jl)).

```julia
chord_length(l::Real, L::Real) = log(2L / π * sin(π * l / L))

function central_charge_profile(S::AbstractVector; L::Integer, cuts=1:L-1, skip::Integer=0)
    sel = [l for l in cuts if skip < l < L - skip]
    fit = linear_fit(chord_length.(sel, L), S[sel])
    return (; c=6fit.slope, c_err=6fit.slope_err, fit)
end

function central_charge_sizes(Ls::AbstractVector, S_half::AbstractVector)
    fit = linear_fit(log.(Ls), S_half)
    return (; c=6fit.slope, c_err=6fit.slope_err, fit)
end
```

The script [`scripts/tfim_entropy.jl`](https://github.com/songofphysics/MLab/blob/main/tensor_networks/scripts/tfim_entropy.jl) finds the ground state at $g = 1/2$ for $L = 20, 30, \dots, 120$ and compares every entropy with the exact free-fermion value.

{% include figure.liquid path="assets/img/projects/tensor_networks/tfim_entropy.png" class="img-fluid" zoomable=true caption="Ising chain at the critical point $g = 1/2$ ($\chi \le 200$). (a) Half-chain entropy of eleven chains, $L = 20$ to $120$, against $\ln L$. (b) Entropy of every cut of the $L = 120$ ground state against the chord length of Theorem 1.2. Filled markers are DMRG, open markers the exact free-fermion entropies, and the dashed lines are the straight-line fits, whose slopes give the central charges in the panel titles." %}

Both plots are straight lines, as the theorem promises, and the DMRG entropies agree with the exact ones to about $3 \times 10^{-6}$. The slopes give

$$\begin{aligned} c &= 0.519 \pm 0.002 \quad \text{(many sizes)}, \\ c &= 0.515 \quad \text{(one state)}, \end{aligned}$$

against the exact $c = 1/2$. The exact entropies give the same two numbers, so the small excess is not a DMRG error. It is a finite-size correction to the formula, which decays only slowly with $L$.

---

## The Spin-1 Chain and the AKLT State

Now for something stranger. In 1983 Haldane predicted that chains of integer spins behave completely differently from chains of half-integer spins<d-cite key="haldane1983nonlinear"></d-cite>. The spin one-half Heisenberg chain is critical, with no gap, while the spin-1 chain has a finite gap and an exponentially decaying correlation function, even though it has no ordinary order at all. To explore this we use the most general isotropic interaction between neighbouring spins 1.

<div class="box-definition" markdown="1" id="def-1-6">

**Definition 1.6.** The **bilinear-biquadratic chain** of spins 1 with open ends is

$$H = \sum_{i=1}^{L-1} \Big[ \cos\theta \; \mathbf S_i \cdot \mathbf S_{i+1} + \sin\theta \, \big( \mathbf S_i \cdot \mathbf S_{i+1} \big)^2 \Big],$$

where $\mathbf S_i$ is the vector of spin-1 operators of site $i$ and the angle $\theta$ sets the balance between the two terms.

</div>

At $\theta = 0$ this is the Heisenberg chain. Between $\theta = -\pi/4$ and $\theta = \pi/4$ the chain is in the **Haldane phase**, gapped and without magnetic order. Below $\theta = -\pi/4$ it **dimerises**, with neighbouring spins pairing up into singlets on every second bond. The total $S^z$ is conserved, so DMRG can again work in one symmetry sector. To build the MPO we write $\mathbf S_i \cdot \mathbf S_j$ as three products of one-site operators and expand the square into nine products ([`src/models.jl`](https://github.com/songofphysics/MLab/blob/main/tensor_networks/src/models.jl)).

```julia
blbq_sites(L::Integer; conserve_qns::Bool=true) = siteinds("S=1", L; conserve_sz=conserve_qns)

# S·S = (S⁺S⁻ + S⁻S⁺)/2 + SᶻSᶻ, as (operator on i, operator on i+1, coefficient)
const _SS_TERMS = (("S+", "S-", 0.5), ("S-", "S+", 0.5), ("Sz", "Sz", 1.0))

function blbq_mpo(sites, θ::Real)
    L = length(sites)
    os = OpSum()
    for i in 1:L-1
        for (A, B, c) in _SS_TERMS
            os += cos(θ) * c, A, i, B, i + 1
            for (A2, B2, c2) in _SS_TERMS
                os += sin(θ) * c * c2, A, i, B, i + 1, A2, i, B2, i + 1
            end
        end
    end
    return MPO(os, sites)
end

const θ_AKLT = atan(1 / 3)
```

One point inside the Haldane phase is special. At $\tan\theta = 1/3$, Affleck, Kennedy, Lieb and Tasaki (AKLT) found the ground state exactly<d-cite key="affleck1987rigorous"></d-cite>. Think of each spin 1 as two spins one-half in a symmetric (triplet) state. Now let the right half of every site form a singlet with the left half of the next site. On each bond, the two spins 1 then contain a singlet, so their total spin is at most 1, never 2. That is all we need.

<div class="box-theorem" markdown="1" id="thm-1-3">

**Theorem 1.3 (AKLT ground state).** At $\tan\theta = 1/3$ the AKLT state is a ground state of the open chain, with energy

$$E_0 = -\frac{2}{3} (L - 1) \cos\theta .$$

</div>

{% details Proof %}
Two spins 1 combine into a total spin $S_{\mathrm{tot}} = 0$, $1$ or $2$. Since

$$\mathbf S_i \cdot \mathbf S_{j} = \tfrac{1}{2} \big[ S_{\mathrm{tot}}(S_{\mathrm{tot}} + 1) - 4 \big],$$

the bond operator $\mathbf S_i \cdot \mathbf S_{i+1}$ takes the values $-2$, $-1$ and $1$ in the three cases, and its square takes the values $4$, $1$ and $1$. At $\tan\theta = 1/3$ a bond term is $\cos\theta$ times

$$\mathbf S_i \cdot \mathbf S_{i+1} + \tfrac{1}{3} \big( \mathbf S_i \cdot \mathbf S_{i+1} \big)^2 ,$$

which equals $-2/3$ for total spin 0, $-2/3$ for total spin 1 and $4/3$ for total spin 2. So each bond term is $\cos\theta \, (2 P_2 - 2/3)$, where $P_2$ projects the two spins onto total spin 2. Summing over the $L - 1$ bonds,

$$H = \cos\theta \left[ 2 \sum_{i=1}^{L-1} P_2^{(i, i+1)} - \frac{2}{3} (L - 1) \right].$$

Projectors have no negative eigenvalues and $\cos\theta \gt 0$, so no state has an energy below $-\frac{2}{3}(L - 1)\cos\theta$. The AKLT state has no total-spin-2 component on any bond, so every $P_2$ annihilates it and it reaches that bound. Hence it is a ground state.
{% enddetails %}

The construction is an MPS. The singlet between two neighbouring sites carries one spin one-half across each bond, so the bond dimension is $\chi = 2$, and the matrices follow from projecting the two halves of each site onto the triplet. The package builds this exact state as a reference.

```julia
function aklt_mps(sites; left::Integer=1, right::Integer=1)
    L = length(sites)
    Σ = [0 1/sqrt(2); -1/sqrt(2) 0]                                         # the bond singlet
    P = (Float64[1 0; 0 0], [0 1/sqrt(2); 1/sqrt(2) 0], Float64[0 0; 0 1])    # triplet, s = +1, 0, -1
    links = [Index(2, "Link,l=$i") for i in 1:L-1]
    ψ = MPS(L)
    for i in 1:L
        s = sites[i]
        if i == 1
            # ... a vector, fixed by the free half spin `left` of the first site
        elseif i == L
            # ... a vector, fixed by the free half spin `right` of the last site
        else
            T = ITensor(links[i-1], s, links[i])
            for k in 1:3, a in 1:2, b in 1:2
                T[links[i-1]=>a, s=>k, links[i]=>b] = (P[k]*Σ)[a, b]
            end
        end
        ψ[i] = T
    end
    return normalize!(ψ)
end
```

There is one loose end, literally. The left half of site 1 and the right half of site $L$ have no partner, so an open chain carries a free spin one-half at each edge. These two edge spins can point either way, which makes the ground state fourfold degenerate, with total $S^z = -1$, $0$, $0$ and $+1$. All four are annihilated by every $P_2$ in the proof above, so at the AKLT point their energies are exactly equal.

DMRG at $\theta = \arctan(1/3)$ finds all of this on its own ([`scripts/aklt.jl`](https://github.com/songofphysics/MLab/blob/main/tensor_networks/scripts/aklt.jl)). For $L = 100$ in the $S^z = 0$ sector it stops at bond dimension 2, its energy $-62.6130976713$ matches [Theorem 1.3](#thm-1-3) to all digits shown, and the middle cut has two Schmidt weights of exactly $1/2$, so the entropy of every bulk cut is $\ln 2$. To see the edge spins we start DMRG in the $S^z = 1$ sector, with the last down spin of the starting state replaced by a zero, and measure $\langle S^z_i \rangle$ along the chain.

```julia
s = blbq_sites(L)
H = blbq_mpo(s, θ_AKLT)
set = DMRGSettings(maxdim=[4, 8, 16], cutoff=1e-12, energy_tol=1e-12)
r0 = ground_state(H, blbq_product_state(s), set)           # S^z = 0
r1 = ground_state(H, blbq_product_state(s; Sz=1), set)     # S^z = 1, the two edge spins up
mz = real.(expect(r1.psi, "Sz"))
```

{% include figure.liquid path="assets/img/projects/tensor_networks/aklt.png" class="img-fluid" zoomable=true caption="The AKLT chain, $L = 100$, DMRG with $\chi \le 16$ (it stays at $\chi = 2$). (a) The local magnetisation of the ground state with total $S^z = 1$. (b) Correlations between two bulk sites at distance $r$ in the $S^z = 0$ ground state, measured from the middle of the chain. Circles show the spin correlation and squares the string correlator of Definition 1.7, both as absolute values on a log scale, with the exact AKLT results as lines." %}

The magnetisation in panel (a) is zero in the bulk and piles up at the two ends, with $\langle S^z_1 \rangle = 2/3$ and a quickly decaying alternating tail. Each half of the chain carries a total of $0.5000$, one free spin one-half per edge. A chain made only of spins 1 thus has spins one-half living at its ends, which is a first hint that the Haldane phase is not as featureless as it looks. Panel (b) shows the second hint, which is the subject of the next section.

---

## String Order and the Haldane Phase

The ordinary spin correlation in the AKLT state dies off exponentially,

$$\langle S^z_i S^z_{i+r} \rangle = \frac{4}{3} \left( -\frac{1}{3} \right)^{r},$$

which is the straight line in panel (b) above, and DMRG follows it down to $10^{-12}$. So there is no magnetic order. But look at a typical configuration of the AKLT state in the $S^z$ basis. A spin with $S^z = +1$ is always followed, after some sites with $S^z = 0$, by one with $S^z = -1$, and then again by a $+1$, because each valence bond passes on the opposite spin. If we deleted all the zeros we would have a perfect antiferromagnet, $+ - + - \cdots$, with the zeros sprinkled in at random. Den Nijs and Rommelse found the correlation function that sees this hidden order<d-cite key="dennijs1989preroughening"></d-cite>.

<div class="box-definition" markdown="1" id="def-1-7">

**Definition 1.7.** The **string correlator** between sites $i \lt j$ is

$$\mathcal{C}^{\mathrm{string}}_{ij} = \Big\langle S^z_i \, \exp\!\Big( i\pi \sum_{i \lt k \lt j} S^z_k \Big) \, S^z_j \Big\rangle .$$

A chain has **string order** if it stays finite as $\lvert i - j \rvert \to \infty$.

</div>

The string $\exp(i\pi S^z_k)$ is $-1$ on every site with $S^z_k = \pm 1$ and $+1$ on every zero. It undoes the alternation of the hidden antiferromagnet, so the string correlator of a perfect "diluted" antiferromagnet does not decay at all. For the AKLT state it is exactly $-4/9$ at every distance<d-cite key="affleck1987rigorous,dennijs1989preroughening"></d-cite>, which is the flat line in panel (b) of the AKLT figure, and DMRG reproduces it to six digits.

In code, $\exp(i\pi S^z)$ is the diagonal matrix $\mathrm{diag}(-1, 1, -1)$ in the basis $+1, 0, -1$, and the whole string is a product of one-site operators, an MPO of bond dimension 1. We always place $i$ and $j$ symmetrically about the middle of the chain, so that neither end of the string comes near the edge spins ([`src/observables.jl`](https://github.com/songofphysics/MLab/blob/main/tensor_networks/src/observables.jl)).

```julia
ITensors.op(::OpName"ExpiPiSz", ::SiteType"S=1") = [-1.0 0 0; 0 1 0; 0 0 -1]

function string_correlator(ψ::MPS, i::Integer, j::Integer)
    s = siteinds(ψ)
    ops = [k == i || k == j ? "Sz" : (i < k < j ? "ExpiPiSz" : "Id") for k in eachindex(s)]
    O = MPO(s, ops)
    return real(inner(ψ', O, ψ))
end

# pairs (i, i + r), centred in the chain
bulk_pairs(L::Integer, distances) = [(i = (L - r) ÷ 2 + 1; (i, i + r)) for r in distances]
```

String order is a property of the whole Haldane phase, not just of the AKLT point. So we can use it to find where the phase ends. The script [`scripts/string_order.jl`](https://github.com/songofphysics/MLab/blob/main/tensor_networks/scripts/string_order.jl) scans $\theta$ from $-\pi/2$ to $0.5$, with extra points around $-\pi/4$, and measures the string correlator between two bulk sites a distance $L/2$ apart.

```julia
θs = sort(unique(round.([-π/2:0.1:0.5; -π/4-0.09:0.03:-π/4+0.09; θ_AKLT]; digits=6)))
set = DMRGSettings(maxdim=[10, 20, 40, 80, 100], cutoff=1e-10, energy_tol=1e-10)
for L in (40, 80)
    s = blbq_sites(L)
    i, j = bulk_pairs(L, (L ÷ 2,))[1]
    strings = scan(θ -> blbq_mpo(s, θ), θs, () -> blbq_product_state(s), set;
                   measure=r -> string_correlator(r.psi, i, j))
end
```

{% include figure.liquid path="assets/img/projects/tensor_networks/string_order.png" class="img-fluid" zoomable=true caption="String correlator between two bulk sites a distance $L/2$ apart, against $\theta$, for $L = 40$ and $80$ (DMRG, $\chi \le 100$, warm-started scan). The dashed horizontal line is the AKLT value $-4/9$, the dotted vertical line the AKLT point $\theta = \arctan(1/3)$ and the dashed vertical line the critical point $\theta_c = -\pi/4$." %}

At the AKLT point both chains give $-0.444444$. Moving towards $-\pi/4$ the string order weakens, slowly at first and then quickly, and below $-\pi/4$ it is nearly gone. For $\theta \ge 0$ the two sizes agree, so the string order there is a property of the infinite chain. Between about $-0.55$ and $0$ the longer chain shows the stronger string order, and closer to $-\pi/4$ the weaker one. Both the distance between the two sites and their distance from the edges grow with $L$, and near the transition the two effects pull in opposite directions. Right at $\theta_c$ the correlator drops from $-0.039$ for $L = 40$ to $-0.024$ for $L = 80$, and it keeps falling as the chain grows, as it must where there is no string order.

<span id="rem-1-3"></span>**Remark 1.3.** The transition looks smooth in the figure, but it is not. The Haldane gap closes at $\theta_c$, so the correlation length on the Haldane side grows without bound as $\theta \to -\pi/4$. Once it exceeds the distance $L/2$ we measure over, the correlator has not yet reached its long-distance value, and the curves round off. Telling a continuous transition from a crossover takes the kind of finite-size scaling we did for the Ising chain, and for this chain the next section shows why that is hard.

---

## The Critical Spin-1 Chain

At $\theta_c = -\pi/4$ the Hamiltonian is integrable. It is the Takhtajan–Babujian point, solved exactly with the Bethe ansatz<d-cite key="babujian1982exact"></d-cite>, and its low-energy physics is a conformal field theory with central charge $c = 3/2$. So [Theorem 1.2](#thm-1-2) should apply again, with a slope three times as large as for the Ising chain.

Two things make this harder. First, the entropy of an open spin-1 chain alternates between even and odd cuts, because at $\theta_c$ the chain is on the verge of dimerising, and the open ends pin the singlets to alternate bonds. The fits therefore use even cuts only. Second, a critical chain with $c = 3/2$ is much more entangled than the Ising chain, so DMRG needs a larger bond dimension. The script [`scripts/blbq_entropy.jl`](https://github.com/songofphysics/MLab/blob/main/tensor_networks/scripts/blbq_entropy.jl) does two things. It finds the half-chain entropy for $L = 20$, $40$, $60$ and $80$, and it grows the bond dimension of the $L = 80$ chain from 64 to 256, restarting each run from the previous state, to see the profile converge.

```julia
θc = -π / 4
even_cuts(L) = 2:2:L-2

# (b) one chain, growing χ (each run starts from the previous state)
s = blbq_sites(Lmax)
H = blbq_mpo(s, θc)
ψ = blbq_product_state(s)
for χ in (64, 128, 256)
    set = DMRGSettings(maxdim=[min(χ, 50), min(χ, 100), χ], nsweeps=20, cutoff=1e-10, energy_tol=1e-9)
    r = ground_state(H, ψ, set)
    global ψ = r.psi
    c = central_charge_profile(entanglement_profile(ψ); L=Lmax, cuts=even_cuts(Lmax), skip=4)
end
```

{% include figure.liquid path="assets/img/projects/tensor_networks/blbq_entropy.png" class="img-fluid" zoomable=true caption="The spin-1 chain at the critical point $\theta_c = -\pi/4$. (a) Entropy of every cut of the $L = 80$ ground state at $\chi = 256$, with even and odd cuts marked separately. (b) The even cuts against the chord length of Theorem 1.2 for $\chi = 64$, $128$ and $256$, with the straight-line fit at $\chi = 256$ (dashed). The panel title also gives the central charge from the half-chain entropies of $L = 20$, $40$, $60$ and $80$." %}

The alternation is striking. Every odd cut carries clearly more entropy than its even neighbours, by about $0.2$ in the middle of the chain and by more near the ends, and each family on its own follows a smooth arch. Against the chord length the even cuts fall on a straight line, and its slope gives

$$\begin{aligned} c &= 1.499 \quad (\chi = 64), \\ c &= 1.588 \quad (\chi = 128), \\ c &= 1.596 \quad (\chi = 256) \end{aligned}$$

from the $L = 80$ profile, and $c = 1.65 \pm 0.01$ from the half-chain entropies of four sizes. The theory says $3/2$.

<span id="rem-1-4"></span>**Remark 1.4.** Two effects pull in opposite directions here. The value at $\chi = 64$ looks perfect but is an accident. A small bond dimension cuts off entanglement, mostly in the middle of the chain where there is most of it, and that flattens the profile and lowers the slope. As $\chi$ grows the estimate moves up and settles near $1.60$, so that is what an $L = 80$ chain really gives. The excess over $3/2$ is a finite-size effect. At the Takhtajan–Babujian point the field theory has a marginal perturbation, whose corrections fall off like inverse powers of $\ln L$ rather than of $L$, so they are still large for any chain we can simulate. The estimate from the half-chain entropies suffers twice, because its four sizes include the short chain with $L = 20$. Longer chains and larger bond dimensions would bring both numbers down towards $3/2$, slowly.

---

## Precision and the GPU

ITensors can run DMRG on an NVIDIA GPU. Every contraction, SVD and eigensolver step then happens on the graphics card, and the package only has to move the tensors there. When CUDA.jl is loaded and finds a working GPU, a small extension registers a function that copies an array, ITensor, MPS or MPO to the GPU, keeping its element type ([`ext/TensorNetsCUDAExt.jl`](https://github.com/songofphysics/MLab/blob/main/tensor_networks/ext/TensorNetsCUDAExt.jl), [`src/device.jl`](https://github.com/songofphysics/MLab/blob/main/tensor_networks/src/device.jl)).

```julia
function __init__()
    if CUDA.functional()
        # both keep the element type, so Float64 stays Float64 on the GPU
        TensorNets._GPU_ADAPTOR[] = x -> x isa AbstractArray ? CuArray(x) : ITensors.NDTensors.cu(x)
        TensorNets._GPU_NAME[] = CUDA.name(CUDA.device())
    end
end

with_eltype(::Type{T}, x::AbstractArray) where {T<:Number} = convert(AbstractArray{T}, x)
with_eltype(::Type{T}, x) where {T<:Number} = NDTensors.convert_scalartype(T, x)

function on_device(x, device::Symbol)
    device === :gpu && return _GPU_ADAPTOR[](x)
    return x isa AbstractArray ? Array(x) : NDTensors.cpu(x)
end
```

Every DMRG script takes `--device cpu`, `gpu` or `auto` and `--precision 64` or `32`, and prepares its MPO and starting state with `on_device(with_eltype(T, x), dev)`. The measurements always happen in double precision on the CPU. Consumer GPUs are much faster in single precision (Float32) than in double precision (Float64), so before trusting any GPU number we need to know what single precision does to the physics.

**Single precision.** The script [`scripts/precision_study.jl`](https://github.com/songofphysics/MLab/blob/main/tensor_networks/scripts/precision_study.jl) repeats the Ising analysis for $L = 40$, $60$ and $80$ and $0.40 \le g \le 0.60$ in three ways, all on the CPU. It runs once in Float64, once in Float32 with a cutoff of $10^{-7}$, and once in Float32 followed by two Float64 sweeps. The table shows the largest error of each against the exact free-fermion results.

|                                | energy error         | gap error          | entropy error      | largest change of $U_L$ | $\nu$   | $z$     |
| ------------------------------ | -------------------- | ------------------ | ------------------ | ----------------------- | ------- | ------- |
| Float64                        | $1.2 \times 10^{-8}$ | $3 \times 10^{-9}$ | $2 \times 10^{-6}$ | $0$                     | $1.027$ | $0.997$ |
| Float32                        | $1.5 \times 10^{-4}$ | $8 \times 10^{-5}$ | $5 \times 10^{-4}$ | $1.7 \times 10^{-3}$    | $1.025$ | $1.000$ |
| Float32, then 2 Float64 sweeps | $1.2 \times 10^{-8}$ | $3 \times 10^{-9}$ | $3 \times 10^{-6}$ | $1 \times 10^{-5}$      | $1.027$ | $0.997$ |

So Float32 is good enough for the critical exponents, which agree with Float64 to about $0.003$, well inside their error bars. The Binder cumulant moves by less than $0.002$. The energies and gaps, on the other hand, are about ten thousand times less accurate.

<span id="rem-1-5"></span>**Remark 1.5.** Some of the Float32 energies come out slightly _below_ the exact ground-state energy, which the variational principle forbids. Rounding errors in the tensors make the MPS not quite normalised and $H$ not quite symmetric, so the energy DMRG reports is no longer a true expectation value. Two sweeps in Float64 afterwards fix this completely, as the last row of the table shows.

**The GPU.** The benchmark ([`scripts/benchmark.jl`](https://github.com/songofphysics/MLab/blob/main/tensor_networks/scripts/benchmark.jl)) times one DMRG sweep of the critical spin-1 chain with $L = 60$ at a fixed bond dimension, on a laptop with an Intel Core i5-8300H (4 cores, 8 Julia threads) and an NVIDIA GeForce GTX 1050 with 4 GB of memory. With $S^z$ conserved the tensors are block-sparse, and these are the seconds per sweep.

| $\chi$ | CPU, Float64 | CPU, Float32 | GPU, Float64 | GPU, Float32 |
| ------ | ------------ | ------------ | ------------ | ------------ |
| $32$   | $1.6$        | $1.5$        | $97$         | $109$        |
| $64$   | $3.4$        | $2.4$        | $117$        | $118$        |
| $128$  | $7.3$        | $5.6$        | $124$        | $124$        |
| $256$  | $33$         | $25$         | $167$        | $150$        |

Without quantum numbers the tensors are dense, and the same sweeps take these times.

| $\chi$ | CPU, Float64 | CPU, Float32 | GPU, Float64 | GPU, Float32 |
| ------ | ------------ | ------------ | ------------ | ------------ |
| $32$   | $2.2$        | $1.7$        | $4.0$        | $3.9$        |
| $64$   | $9.4$        | $5.8$        | $8.6$        | $9.8$        |
| $128$  | $35$         | $20$         | $27$         | $21$         |
| $256$  | $144$        | $80$         | $232$        | $96$         |

On this laptop the CPU wins everywhere, and by a lot. The block-sparse tensors that make the CPU fast are a poor fit for the GPU, which spends its time handling many small blocks one after another, so a block-sparse GPU sweep takes 100 to 170 seconds whatever the bond dimension. Dense tensors suit the GPU better, but they cost so much more work that the CPU with blocks stays ahead, 25 seconds against 96 at $\chi = 256$. And the GTX 1050, like most consumer cards, computes in Float64 at only a small fraction of its Float32 speed. Even single precision does not rescue the GPU for a whole calculation. The critical spin-1 run of the previous section took 2 h 10 min on the GPU in Float64 and 4 h 10 min in Float32, because the looser Float32 tolerance needed up to three times as many sweeps to settle.

So with `--device auto` the package uses the GPU only from $\chi = 1024$ upwards, a size none of the scripts reach, and on this laptop every figure on this page comes from the CPU in double precision. A larger GPU with fast double precision would move the crossover to smaller bond dimensions, and the same code would use it without changes. On the CPU the conserved quantum numbers pay off handsomely, with a block-sparse sweep at $\chi = 256$ three to four times faster than a dense one.

To run everything yourself, see the [README](https://github.com/songofphysics/MLab/tree/main/tensor_networks). `bash setup.sh` installs Julia and the packages, `bash run.sh test` runs the tests, and `bash run.sh figures` makes every figure on this page.

---

## Final Remarks

We started from the observation that a random quantum state of $L$ spins is hopelessly entangled and needs all $2^L$ of its numbers, while the ground states of local Hamiltonians are not and do not. Matrix product states store exactly the entanglement such a ground state has, and DMRG finds the best one by solving a small eigenvalue problem over and over as it sweeps along the chain. With it, the Ising chain gave up its critical point, its two exponents $\nu$ and $z$ and its central charge $c = 1/2$, all checked against the exact free-fermion solution. The spin-1 chain showed a phase with no magnetic order but with spins one-half at its edges and a hidden string order, which DMRG reproduced exactly at the AKLT point, and a critical point where the central charge creeps towards $3/2$ only as fast as a logarithm allows.

Matrix product states are tailored to one dimension, where a cut through the chain crosses a single bond. In two dimensions a cut crosses a whole line of bonds, the area law allows the entropy to grow with the length of that line, and the bond dimension an MPS needs grows exponentially with the width of the system. Tensor networks that are built for two dimensions exist, but contracting them exactly is itself a hard problem. So how far can the idea of storing just the entanglement a state needs be pushed?

---

## Further Reading

These are good places to go deeper into tensor networks and the physics of this page.

- Ulrich Schollwöck, "The density-matrix renormalization group in the age of matrix product states"<d-cite key="schollwock2011dmrg"></d-cite>. The standard review of DMRG in the language of matrix product states, with everything from the SVD to time evolution. It is long and thorough, and [free on arXiv](https://arxiv.org/abs/1008.3477).
- Román Orús, "A practical introduction to tensor networks"<d-cite key="orus2014practical"></d-cite>. A gentler start, with lots of pictures, that also covers the two-dimensional networks mentioned in the final remarks. It is [free on arXiv](https://arxiv.org/abs/1306.2164).
- Matthew Fishman, Steven R. White and E. Miles Stoudenmire, "The ITensor software library for tensor network calculations"<d-cite key="fishman2022itensor"></d-cite>. The library behind every calculation on this page, with a clear explanation of how its tensors, quantum numbers and DMRG work.
- Subir Sachdev, _Quantum Phase Transitions_<d-cite key="sachdev2011quantum"></d-cite>. The textbook on phase transitions at zero temperature. Its chapters on the Ising chain cover the exact solution and the critical exponents used here.
- Pasquale Calabrese and John Cardy, "Entanglement entropy and quantum field theory"<d-cite key="calabrese2004entanglement"></d-cite>. Where the formula of [Theorem 1.2](#thm-1-2) comes from, including the open chains used on this page.
- Don N. Page, "Average entropy of a subsystem"<d-cite key="page1993average"></d-cite>. A two-page paper that derives the formula of [Theorem 1.1](#thm-1-1) for random states. It is [free on arXiv](https://arxiv.org/abs/gr-qc/9305007).
- Ian Affleck, Tom Kennedy, Elliott H. Lieb and Hal Tasaki, "Rigorous results on valence-bond ground states in antiferromagnets"<d-cite key="affleck1987rigorous"></d-cite>. The paper that introduced the AKLT state and proved that it has a gap.
- Marcel den Nijs and Koos Rommelse, "Preroughening transitions in crystal surfaces and valence-bond phases in quantum spin chains"<d-cite key="dennijs1989preroughening"></d-cite>. The origin of the string order parameter, found by way of crystal surfaces, which is a good reminder that physics is more connected than its textbooks.
