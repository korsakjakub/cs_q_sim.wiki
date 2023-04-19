# 19.04.2023
- Explore spring layout algorithms to distribute secondary molecule spins
- Work on thesis in overleaf more
- Add tests to new methods
- Everything below as well

# 12.04.2023
- > Find geometries for a specified list of interaction coefficients
  - Ex. all particles in the same plane but with different distances from central atom
  - Add constraint: minimal distance between molecules ~1\mu m, maybe optimize over angles if they cannot lie in the same plane
- Generate results for things we already have implemented for various values of tilt angle
- Spend some time in Overleaf

# 29.03.2023
- Add parameter to configuration - total spin up number (int/NaN). Limit the size of eigenbasis
- Manually provide interaction strength - ex. gaussian with parameters (mu, sigma)
- Find geometries for a specified list of interaction coefficients
- Dynamics: Find differences in dynamics for: exact and random distribution
- Random distribution: purely random, or with errors from exact positions (angles - vars)
- Force => interaction strength
- (*) Total spin number - list, and then initial ket - list


# 22.03.2023
- Cube - done
- The rest of platonic solids
- Uniform distribution on a sphere
- Find differences in dynamics for: exact and random distribution
- The indexing problem for 3-d shapes -> should we order them somehow?

# 15.03.2023
- Geometries to investigate:
  - Platonian solids
- Plot "force" coefficients as a function of angles
- For different geometries compare (ex.) decoherence - maybe the relation with "amplitude" of forces is different?
- Compare dynamics for XX vs. XXX for the same ranges of parameters. Are the dynamics similar? If not, maybe let's find such parameters which give similar results.
- For different geometries (and different distances between molecules) find out the effect of toggling the Zeeman term on evolution of central spin

# 06.03.2023 (!)
The results aligned.
Key takeaways:

- never create dictionaries with floats as keys
- when working with floats test for precision

![image](https://user-images.githubusercontent.com/24191597/223285242-d0afd0f6-c0d6-4944-b524-a0a6ec864440.png)


# 27.02.2023

Our programs produce slightly differing results:

![](https://raw.githubusercontent.com/korsakjakub/cs_q_sim/7e28124830c363a7e14309caf3932b4a8aa47f75/jd_jk_comparison_27022023.png)

- It appears, that Gonum sometimes produces non-orthonormal eigenbases (there is a non-vanishing inner product between eigenvectors of degenerate energies)
- Proposed solution: group eigenvectors for each energy, and perform GS orthogonalization on each tuple.

# 23.01.2023
- angle $\beta$

$$ \cos^2\theta_j := \cos^2 \left(\frac{2\pi(j-1)}{N_b}\right) \sin^2\beta$$

- $r_0 \approx 1.5 \mathrm{\mu m}$
- indices are set-up s. t. slot No. 1 stays in the XZ plane
- positions of bath states are given by:

$$ X_j = r_0 \cos \left( \frac{2\pi(j-1)}{N_b}\right)\cos\beta $$

$$ Y_j = -r_0 \sin \left( \frac{2\pi(j-1)}{N_b}\right) $$

$$ Z_j = r_0 \cos \left( \frac{2\pi(j-1)}{N_b}\right)\sin\beta $$

# 16.01.2023
- debugging of time evolution simulation
  - check (and fix) the calculation of inner products - the basis changes!

  $$\langle E_i | \psi(t=0) \rangle \equiv \sum_j \langle E_i | f_j \rangle\langle f_j | \psi(t=0) \rangle,$$

  if $\\{\ket{E_i}\\}$ is the eigenbasis, and $\\{\ket{f_j}\\}$ is the computational basis (Foch basis)
  - don't use the simpler $(B^0 - B)$ formula in the magnetic Hamiltonian term. It only works in a specific setup. Instead use:

  $$H_\text{magnetic} = B^{(0)} S_z^{(0)} + \sum_{j=1} B S_z^{(j)}$$

# 09.01.2023
- time evolution simulation still not finished
- now instead of h = 1, we take \hbar = 1

# 19.12.2022
- expected value of central spin with respect to time (and bath spins as well)
- evolution of entanglement between certain pairs of bath spins (entropy)
- dark states, bright states
- classify eigenstates of H as bright or dark

## dark and bright states

Eigenstates of the _XX_ model can be classified as bright and dark.
- Dark eigenstates: $\\{\ket{\mathcal{D}}\\} \sim \ket{\Uparrow} \otimes \sum_\text{bath} \ket{\ldots}$
- Bright eigenstates: $\\{\ket{\mathcal{B}}\\} \sim \ket{\Uparrow} \otimes \ldots + \ket{\Downarrow} \otimes \ldots$

## prediction: Central spin z
$$\left\langle T_z(t) \right\rangle = \frac{1}{2} \sum_{\\{\mathcal{D}\\}} \Vert \bra{\psi(t=0)}\ket{\mathcal{D}}\Vert^2$$
possible direction: How does this depend on parameters
- particles' geometry
- initial state


# 13.12.2022
- `results_io.go`
  * save calculations outputs to csv files
  * read from csv into ResultsIO struct for easy plotting
  * name is a timestamp, and metadata with config are printed in first 2 lines
- figures now also have a timestamp as a name

# 7.12.2022
- system.go
  * recipe for $H_{XX}$ using `spin.go` and `many_body.go`
  * diagonalization using `mat.Factorize`
    * procedure shall be concurrent - use channels
- `*_plot.go`
  * functions for plotting interesting quantities
- `cmd/quantum_simulator/*.go`
  * in different files sweeps over different parameters so that calculations can be put in parallel
