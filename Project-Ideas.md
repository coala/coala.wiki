Please see also https://github.com/coala-analyzer/coala/wiki/Writing-a-Thesis-with-coala .

# Documentation

coala needs user documentation. This includes mainly:

 * Addition of man pages (https://github.com/coala-analyzer/coala/issues/68)
 * Addition of more in-code documentation (https://github.com/coala-analyzer/coala/issues/182)
 * Finding a way to get some in-code documentation translated (https://github.com/coala-analyzer/coala/issues/191)

# HTML Output

This makes coala a suitable instrument for continous integration. Aim is to make coala generate HTML pages for results like https://scrutinizer-ci.com/g/coala-analyzer/coala/inspections/acb0f1d1-cfc2-40c0-babe-f12be39e439f/issues/?status=all. coala internally already supports 'pluggable' output objects. This task would be to Mockup and write a HTML output module (https://github.com/coala-analyzer/coala/issues/965)

# coala git integration

This allows to run coala over a commit or the current changes. Ideally support for hg and others may be added later. Take inspiration from git-lint.

# Linter integration

A very easy way to cover a broad spectrum of analysis routines is wrapping linters into coala. Take inspiration from git-lint.