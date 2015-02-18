# Language Independent Textual Parsing

This project is about enabling coala to do some textual analysis almost independently from the programming language.

This includes:

 * Add ability to parse and access language settings (easy, parsing utilities are already capable of parsing settings from various sources)
 * Add generic parsing methods for those simple things which are somewhat same in every language, for many a regexp with some language dependent values is enough:
   * Comments
   * Strings
   * Identifiers (maybe differentiation: constants?)
   * Scope level
   * ...
 * Write some useful bears with this. E.g.:
   * Checking identifiers with a regex
   * Checking if indentation is appropriate to scope

See https://github.com/coala-analyzer/coala/issues/250

# Documentation

coala needs user documentation. This includes mainly:

 * Addition of man pages (https://github.com/coala-analyzer/coala/issues/68)
 * Addition of more in-code documentation (https://github.com/coala-analyzer/coala/issues/182)
 * Finding a way to get some in-code documentation translated (https://github.com/coala-analyzer/coala/issues/191)

# GUI

Make coala usable via a GUI. coala internally supports 'pluggable' output objects. This task would be to:

 * Make coala able to support asynchronous outputters (https://github.com/coala-analyzer/coala/issues/252)
 * Mockup and write a GUI output module (https://github.com/coala-analyzer/coala/issues/155)

# HTML Output

This makes coala a suitable instrument for continous integration. Aim is to make coala generate HTML pages for results like https://scrutinizer-ci.com/g/coala-analyzer/coala/inspections/acb0f1d1-cfc2-40c0-babe-f12be39e439f/issues/?status=all. coala internally already supports 'pluggable' output objects. This task would be to:

 * Make coala able to support asynchronous outputters (https://github.com/coala-analyzer/coala/issues/252)
 * Mockup and write a HTML output module (https://github.com/coala-analyzer/coala/issues/277)

# IDEOutputter

Make coala usable from an IDE. coala internally supports 'pluggable' output objects. This task would be to:

 * Make coala able to support asynchronous outputters (https://github.com/coala-analyzer/coala/issues/252)
 * Write an IDEOutput object that exposes coalas events and signals via dbus or so (https://github.com/coala-analyzer/coala/issues/4)
 * Maybe integrate it with gnome-builder/LibIDE