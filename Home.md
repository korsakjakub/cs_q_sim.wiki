# Welcome to the Central spin quantum simulator wiki!

This is the repository for my master's thesis conducted under supervision of Dr. Jacek Dobrzyniecki and Prof. Michał Tomza.    

# Getting started:

Just run make
```
make (build|test|clean)
```

For running, use the printed out binary with `-f` flag for each config file,

Or also run make, but with Docker
```
make (docker-build|docker-clean)
```

Calculation outputs are written to [/outputs](https://github.com/korsakjakub/cs_q_sim/tree/main/outputs) and figures to [/figures](https://github.com/korsakjakub/cs_q_sim/tree/main/figures).

All simulations are parametrized by values defined in [config files](https://github.com/korsakjakub/cs_q_sim/blob/main/config)