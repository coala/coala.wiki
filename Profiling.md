Results of profiling coala:

- [x] coala retranslates globs again and again in icollect/fnmatch
- [x] `yield_ignore_ranges` takes some time, we reduced it from 4 to 3% execution time by not lowering all lines