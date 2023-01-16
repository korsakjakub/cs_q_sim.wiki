# 16.01.2023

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
