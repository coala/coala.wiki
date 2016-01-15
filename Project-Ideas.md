Please see also https://github.com/coala-analyzer/coala/wiki/Writing-a-Thesis-with-coala .

# Documentation

Possible mentor: @sils1297

coala needs user documentation. This includes mainly:

 * Addition of man pages (https://github.com/coala-analyzer/coala/issues/68)
 * Addition of more in-code documentation (https://github.com/coala-analyzer/coala/issues/182)
 * Finding a way to get some in-code documentation translated (https://github.com/coala-analyzer/coala/issues/191)

This project is not suited for a GSoC since it isn't mainly about actual code.

# coala git integration

Possible mentor: @sils1297
Possible co-mentor: @fneu

This allows to run coala over a commit or the current changes. Ideally support for hg and others may be added later. Take inspiration from git-lint.

# Extend linter integration

Possible mentors: @sils1297, @AbdealiJK, @Makman2

A very easy way to cover a broad spectrum of analysis routines is wrapping linters into coala. Currently we have a `Lint` and a `CorrectionBasedBear` class that need to be merged into one more powerful class. Based on that a selection of linters can be implemented rapidly without any big time effort.

# Generic Spacing Correction

Possible mentors: @Makman2, @sils1297

The goal of this project is to create and implement an algorithm that is
configurable to various algorithms that figures out the right indentation
for as many programming languages as possible.

The algorithm must at least handle:

- Keywords (function declaration, if statements, ...)
- Hanging indent (various brackets, ...)
- Automatic line breaking (too long strings, seperating expressions, surrounding
  expressions in brackets, ...)

It should use language definitions which coala already has.

Basic versions that simplify this task contain the MatlabIndentationBear (which
is fairly simple and Matlab/Octave specific but shows a feasible approach that
can be extended) and the SpaceConsistencyBear (that shows how easy we make
tab/spaces handling for you). The PEP8Bear/autoflake/flake is an example how a
more sophisticated algorithm specific to a programming language might work.