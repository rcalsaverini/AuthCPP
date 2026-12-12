# AuthCPP

The original C++ simulation code used in Rafael S. Calsaverini's doctoral research on the statistical mechanics of social organization.

**Maturity: Historical.** Research code from 2011, preserved for its connection to the thesis. Not actively maintained; modern build compatibility is unverified.

The model investigates the emergence of authority and hierarchical structures in interacting agents. The graph energy in [src/Agent.cpp](src/Agent.cpp) combines edge count and average shortest-path length, balancing connection costs against communication distance.

## Related research

- [Doctoral thesis: Tópicos em Mecânica Estatística de Sistemas Complexos](https://github.com/rcalsaverini/Thesis)
- [Thesis defense presentation](https://github.com/rcalsaverini/ThesisPresentation)

## Source and build

`src/` and `include/` contain agent, graph and simulation code. The historical [Makefile](Makefile) uses GNU C++, igraph and GSL; inspect it before attempting `make` on a modern system. [Readme](Readme) preserves the original development notes.
