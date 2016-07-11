Results of profiling coala:

- [x] coala retranslates globs again and again in icollect/fnmatch
- [x] `yield_ignore_ranges` takes some time, we reduced it from 4 to 3% execution time by not lowering all lines
- [x] `coala-delete-orig` takes a lot of as it's globbing through everything. We have determined that python 3.5's pathlib globbing is about twice as fast as our builtin globbing.

# Tools

## Profiling

snakeviz - interactive, but not that helpful

## Callgraphs

https://github.com/jrfonseca/gprof2dot - reasonable, noninteractive png