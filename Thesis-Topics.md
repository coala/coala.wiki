This page lists possible topics for theses, written at a partner university, in cooperation with/using coala. Some texts are not yet fully phrased but already contain the needed ideas to start and are marked appropriately.

Some proposals contain a preparation task which is a nontrivial task that can help to get you started with a related component of the coala source code that will help you accomplishing your goal.

# Develop and implement debugging API (Unfinished)

(PJ: Please add/clarify information, so that people not familiar with coala, will understand the points. Also, please motivate the points.)

The task of this thesis is to design and implement a debugging interface for coala. This consists of several tasks:

- [ ] Implement profiling for bears (See https://github.com/coala-analyzer/coala/issues/565) (Preparation task) (PJ: What does profiling mean in this context?)
- [ ] Design an API that allows to write arbitrary Debugger objects. Probably one wants to be able to inspect HiddenResult objects based on some optional metadata signaling which plugins are compatible. (PJ: What are HiddenResults/metadata signaling?)
- [ ] Implement the API
- [ ] Implement a debugger for graphr graph data (PJ: What are the underlying ideas for the debugger? What methods should be used? What are typical use cases?)

(This would be done together with our partner university.)

# Implement Language Independent Program Transformations (Unfinished)

This thesis is not yet ready to work upon because prerequisites are missing. (E.g. a graphr API for coala which may well be developed soon.)

This thesis consists out of:

- [ ] Creating a use/follow graph of source code for at least one particular language.
- [ ] Writing an analysis algorithm on top of this graph using graphr. Examples:
    - Dead code analysis -> remove those nodes.
    - Large function analysis -> identify clusters and extract into methods.
- [ ] Write back the graph into the language to create coala results.

(This would be done together with our partner university.)