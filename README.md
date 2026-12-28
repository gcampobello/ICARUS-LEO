# ICARUS-LEO

This repository accompanies the paper *"Understanding In-Network Caching for LEO
Satellite Networks: A Physical-Layer Perspective"* by G. Campobello and M. Amadeo
(submitted to Computer Networks, 2026). The paper investigates in-network
caching for LEO satellite networks from a physical-layer perspective and presents
**ICARUS-LEO**, a simulator that extends the [Icarus](https://github.com/icarus-sim/icarus) in-network-caching framework
(Saino, Psaras and Pavlou, SIMUTOOLS 2014) to content delivery over LEO satellite
constellations.



## Contents

This repository provides documentation and examples:

- **Documents**
  - [**Architecture**](docs/ICARUS-LEO-Architecture.pdf) — what the simulator does and its architecture. 
  - [**User guide**](docs/ICARUS-LEO-UserGuide.md) — how to use the simulator. 
- **[Examples](docs/examples/ABOUT.md)** — worked examples, each with the exact
  configuration and the resulting interactive session viewer. The viewers open
  in the browser at <https://gcampobello.github.io/ICARUS-LEO/>.
  
## Accessing the simulator

A demo web service to run ICARUS-LEO online is available at [icarusleo.eu.pythonanywhere.com](https://icarusleo.eu.pythonanywhere.com).

For scenarios the online demo cannot run (parameter sweeps, very large runs, or TLE/custom topologies), you can prepare a configuration
with the config builder, as described in the user guide
([`docs/ICARUS-LEO-UserGuide.md`](docs/ICARUS-LEO-UserGuide.md)), and email it, as
an attachment, to the address below.

Prof. G. Campobello, Department of Engineering, University of Messina, Italy.
Email: [gcampobello@unime.it](mailto:gcampobello@unime.it)

The configuration file can be prepared and downloaded at
<https://gcampobello.github.io/ICARUS-LEO/>, where the config builder opens as a
web page.

Requests are reviewed individually and accepted where the computational effort
involved is limited. In response, you will receive a link to download the output
produced by the simulator (a `.pkl` file and/or an interactive session viewer).

## How to cite

If you use ICARUS-LEO, including results obtained with the online demo, please cite the accompanying paper (see the reference at
the top). Citation metadata is provided in [`CITATION.cff`](CITATION.cff); on
GitHub you can use the "Cite this repository" button.

## Licence

- The source code in this repository is licensed under GPL-2.0-or-later
  (see [`LICENSE`](LICENSE)), the same licence as
  [Icarus](https://github.com/icarus-sim/icarus), which ICARUS-LEO extends.
- The documentation and text are licensed under
  [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- The loss trace in [`docs/trace/`](docs/trace/) is distributed under
  [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), like the LENS
  dataset it is derived from; see [`docs/trace/README.md`](docs/trace/README.md)
  for its  origin and the works to cite.
- Content reproduced from the accompanying paper, such as figures and tables,
  follows its copyright and the publisher's sharing policy.

See [`NOTICE`](NOTICE) for details.
