# Configuration architecture
- Let's have a single large struct for Config
- Separate it into modules for clarity and documentability
- For a specific simulation let's only set the fields that we need
- For each simulation let's specify which fields are mandatory - pass it into Validate function
- Then we can provide *multiple* config files which have onion-like layered structure
- The program will parse them one by one and overwrite any overlapping values
- This way we can have a single general config with the bare minimum, and complete it with some more specific configurations

# Using total spin conserving property of $H_{XX}$ to drastically reduce dimensionality
- $H_{XX}$ does not change total spin value of the system
- $\implies$ we can restrict the basis of calculations to only vectors with a specific # of spins up $u$
- For $N$ body system this makes the reduction

$$ 2^N \longrightarrow \mathrm{binom}(N, u)$$

For example $2^{13} = 8192$ and $\mathrm{binom}(13, 7) = 1716$.


# Anticipated Go's speed:
- [spzala19/Multiprocessing-with-golang](https://github.com/spzala19/Multiprocessing-with-golang)
- [comparison for web-like tasks](https://djangostars.com/blog/my-story-with-golang/)
- [general overview](https://www.stxnext.com/blog/go-go-python-rangers-comparing-python-and-golang/)
- [tips on optimizing diagonalization speed to match numpy](https://github.com/gonum/gonum/issues/511)
- [different strategies on utilizing CPU with Go](https://liamhieuvu.com/utilize-cpu-with-golang)
