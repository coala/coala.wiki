This page contains additional information for the distributed systems project for the TU Berlin. More information about the actual project is available [here](http://www.cit.tu-berlin.de/menue/lehre/wintersemester_1516/bachelor-projekt_verteilte_systeme/).

# Aim

There are two partial goals for this project related to coala:

- [ ] Interfacing coala with the web interface (running it on code, showing results)
    - [ ] Includes writing an HTML output for coala
    - [ ] Extension 1: Exposing configuration options for selected bears
- [ ] Create an API to use graphr from coala

## Interfacing coala with graphr

There is the technical hurdle of interfacing python with java. It is probably thoughtful to use [Py4J](https://www.py4j.org/index.html).