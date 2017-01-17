# Things to Know Before Applying

Please also see https://github.com/coala/coala/wiki/Writing-a-Thesis-with-coala if you're interested in scientific work. Students are expected to work out a full project proposal in cooperation with us, especially the mentor. Any application without prior contribution to coala cannot be evaluated and will be rejected. We will help you by aiming your proposal to reasonable goals but we won't proofread it. (You can ask fellow students to do that!)

http://coala.io/newcomers will help you getting started with coala.

## Contacting Us

You can contact all mentors and admins on our Gitter coala GSoC channel <https://gitter.im/coala/coala/gsoc> or on #coala-gsoc on IRC (the channels are mirrored).

The following people will likely be administering GSoC in 2017:

- [@sils](https://github.com/sils)
- [@fneu](https://github.com/fneu)
- [@sims1253](https://github.com/sims1253)

The following people will likely be mentoring GSoC in 2017:

- [@sils](https://github.com/sils)
- [@fneu](https://github.com/fneu)
- [@jayvdb](https://github.com/jayvdb)
- [@udayan12167](https://github.com/Udayan12167)
- [@adtac](https://github.com/adtac)
- (Add your name here)

If you have particular questions or problems with a mentor (or an admin), feel free to approach our GSoC administrators privately on [Gitter](https://gitter.im/coala/coala/gsoc) so we can help you resolving it. If you have problems contacting your mentors, contact us ASAP.

## Working out a Proposal

**See also**: An example project from a student in GSoC 2014 (a GNOME+coala project) - [link](https://docs.google.com/document/d/1ytuj-WzzHcHm_BZdJ7pK25CJzPHlHw2AIlfv7UQivlE/edit)
 
Please design your project in a way that you have **multiple checkpoints**. We'd like you to specify at least three partial goals so if something goes wrong for a valid reason, we can rearrange your schedule meaningfully. Each of those goals has to be merged into the main coala codebase in order for it to be considered "complete". You should be aware of what that involves for you (writing tests, going through extensive code review, learning :), reiterating).

You can use any project idea listed here or one that came out of your mind - however be sure to make us aware of your plans and start planning your project with us so we can coordinate and - in the worst case - prohibit waste of time from your side. At all cost make sure you find something that interests you. We want this to be a fun and educating experience for you!

Use the "draft" feature on the GSoC system, submit your draft early, get a lot of helpful feedback from us!

#### Writing the proposal

Please follow the **proposal template** at [PSF-ApplicationTemplate2016](https://wiki.python.org/moin/SummerOfCode/ApplicationTemplate2016). All fields are required if not explicitly indicated otherwise. While following the application template you can consider doing an illustration of your proposed solution as it makes the application much more intuitive.

For writing your proposal we recommend using **Google Docs** https://www.google.com/docs/about/.

**In the `code sample` section:** Please list links to your contributions to coala **or any other OpenSource project**. Your contributions may or may not be available on github or related to coala!
For example, to list your contributions to coala you can mention:
 - https://github.com/coala/coala/commits/master?author=YOUR_USER_NAME for coala repo
 - https://github.com/coala/coala-bears/commits/master?author=YOUR_USER_NAME for coala-bears repo
You may also mention specific issues/commits using the commit id if you want us to take a look at that.

**In the `extra information` section:** We'd like the following sub-org specific info for coala:

- Will you be able to join us for a conference such as EuroPython or GUADEC and present your work if at least partial sponsorship will be provided? (See https://github.com/coala/coala/wiki/Conferences-Upcoming)
- We love having twitter handles so we can tell people publicly about your great project and successes at <https://twitter.com/coala_analyzer>! (Not required but recommended.)

If needed, you can get further information about GSoC at <http://write.flossmanuals.net/gsocstudentguide/what-is-google-summer-of-code/>.

## What Happens When you get Accepted

There are a few things you should be aware of:

1. In order to pass the evaluations we require your contributions to be reviewed and merged. Your mentor should ordinarily review your work within 24 hours, but be prepared for lots of constructive feedback. **If no significant portion of your code is merged by the midterms, we cannot pass you. If your code isn't merged by the final evaluations we cannot pass you.** (If something goes wrong unplanned that's all good, just change the exact goals together with your mentor. Things like this happen and we know about that :).)
2. You should be already aware that we require full test coverage for your code to be accepted.
3. We require you to do a blog post at least every two weeks, it will be aggregated on <http://planet.coala-analyzer.org/>.
4. Your mentor will do a weekly meeting with you to make sure none of your questions remain unasked. :)
5. Sooner or later you will be (or have already been) asked to review PRs of other students and newcomers. Code review is not an activity for some privileged members of the community but an important experience that should be part of your GSoC! Of course especially in the beginning we'll be there to guide you to that so don't worry!

# Google Summer of Code 2017 - Possible Projects (UNTRIAGED)

Please follow this template for new projects:

```markdown
## Project Name

**Possible Mentors:** @someone, @else
**Difficulty:** low/medium/high
**Requirements:** Affinity with the coala core
**Related issues:** https://...

### Description

Describe what needs to be done.

### Midterm Milestone

The midterm evaluation will pass only if:

- what is defined here is achieved.
- all code for the above is reviewed and **merged**.

(There are no exceptions. Code has to be merged. Goals can be redefined if they turn out to be unrealistic by the mentor together with the student.)

### Final Milestone

Your project idea will be approved if:

- at least two mentors are given.
- a difficulty, the requirements and related issues are given.
- at least the midterm and the final milestone are properly defined. More possible!
- the description is concise and not too fuzzy.
- the goals section describes exactly what needs to be achieved for the student to pass.
    - all code has to be reviewed and merged. No exceptions on that.
```

## Improve Diff Handling

**Possible mentor(s)**: @sils, @jayvdb

We want the bears to be able to submit multiple possible patches for one problem and patch generators for one problem. In the end, users should be able to choose between different patches (e.g. for different possible spelling corrections) and perform e.g. variable renamings (coala asks them for the new name and the generated function provided by the bear will generate a patch from that).

That needs some concept (to be worked out for the proposal together with us before application submission), implementation in the core infrastructure (the main part) and adaption of editor plugins (if needed) and the CLI.

**Difficulty**: Easy/Medium

**Requirements**: Talk to us about your proposal! The concept needs to be solid.

**Related issue(s)**: https://github.com/coala/coala/issues/1021


***


## Jenkins Plugin

**Possible mentor(s)**: @fneu, @Udayan12167, @jayvdb

Jenkins has some neat way to show code analysis results - let's use that to provide Jenkins users an awesome usability! The result of this project should be a full fledged Jenkins integration, living in an own repository with a full testsuite.

If you find this fun you'll be the one knowing this component best and will get the chance to maintain it on your own if you want - always with the support of the community guarding your back of course.

**Difficulty**: Medium

**Requirements**: Interaction with the Jenkins community and the submission of a patch to Jenkins would be preferred.

**Related issue(s)**: https://github.com/coala/coala/issues/2757
***


## Extend linter integration

**Possible mentor(s)**: @sils, @AbdealiJK, @Makman2, @fneu, @jayvdb

A very easy way to cover a broad spectrum of analysis routines is wrapping linters into coala. Currently we have a `Lint` class which simplifies this integration. Based on this class, a large selection of linters can be implemented rapidly. A tutorial on writing linter bears is available at
 
[https://coala.readthedocs.io/en/stable/Users/Tutorials/Linter_Bears.html](https://coala.readthedocs.io/en/stable/Users/Tutorials/Linter_Bears.html).

This project proposal should contain a concrete list of linters that are wrapped together with concrete improvement proposals to the `Lint` class if needed. Because implementing a linter bear is a rather trivial task it is highly recommended to spice up the project with something interesting, like adding automatic dependency installation to the Lint class. Improving integrations by adding more options can also be part of this.

Upstream contributions to linters are encouranged, e.g. to add auto fixing abilities.

**Difficulty**: Easy


***


## Debugging and profiling bears

**Possible mentor(s)**: @sils, @Makman2, @Udayan12167

If someone writes a bear he/she needs to test it and comes likely to the step where debugging is needed.
In this project the participant shall develop a system to easily step into the analysis code (likely
using the `Pdb` module already integrated into Python) and step out as soon as the analysis finished.

On this way it would be useful retrieving profiling information while debugging/running.

**Difficulty**: Medium

**Requirements**: Familiarity with `pdb` is a plus.

**Related issue(s)**: https://github.com/coala/coala/issues/565, https://github.com/coala/coala/issues/1101


***


## coala and GNOME Builder

**Possible mentor(s)**: @AbdealiJK, @sils (co mentored by Christian Hergert from GNOME)

coala has plugins for gedit, sublime and atom. We'd like to extend this selection. One important thing is the GNOME builder integration that has to be and can be done properly (with settings via some UI, there's an API for that.) This project might be done in cooperation with GNOME and result in a better plugin API for GNOME Builder in which case it will be co mentored by the creator of Builder.

**Difficulty**: Medium

**Requirements**: You should sync up with Christian Hergert from GNOME and submit a patch to GNOME Builder.


***


## coala and Kate/KDevelop/KWrite

**Possible mentor(s)**: @AbdealiJK, @sils, @fneu

coala has plugins for gedit, sublime and atom. We'd like to extend this selection. One important thing is the Kate and KDevelop integration that has to be and can be done properly (with settings via some UI). This project might be done in cooperation with KDE. It's majorly meant for developers who currently use KDevelop and KDE based editors to get the capabilities of coala easily!

**Difficulty**: Medium

**Requirements**: You should definitely sync up with the KDE people and submit a patch!


***


## Better editor support

**Possible mentor(s)**: @AbdealiJK, @sils

This project would need to implement several plugins for several editors. Ideally that list should include vim, emacs, IntelliJ/PyCharm, Notepad++, and many more. Part of this project would be coming up with an efficient strategy to make sure all plugins are tested and maintained properly.

**Supporting the plugin** 

We consider any bit of code "supported" only if we have regular Continuous Integration and tests running to ensure it works. What this involves for this project is to setup tests for the current editor plugins. And then to configure the CI to run these tests once in a few days using the newest coala version. For some editors like sublime and gedit, running tests is not easy and there is no api to do it. In such cases we would want to use dogtail (a GUI tester) or similar to do this.

**Documentation**

We need better documentation on how to write a plugin and setup the CI for it. We could take 2-3 plugins and write details instructions on how they were made.

**Making plugins**

Developers are lazy. Hence, we need to be able to provide coala to them right inside editors and IDEs. This could involve any from the huge list of editors at https://en.wikipedia.org/wiki/List_of_text_editors or any that you personally like :)

**Difficulty**: Medium


***


## coala Website

**Possible mentor(s)**: @AbdealiJK, @sils

This project involved design skills and front-end programming knowledge. It involves creating a website for coala. First phase would involve ideating on a good design. Once the design is set we would decide on
which frameworks to use and implement the design. We have a brainstormed overview of the website and it's structure available at <https://app.moqups.com/coala/YLGaMKWoDy/view/>.

Languages: Core frontend languages - HTML, CSS, JS (Maybe coffeescript, Angular and Less also -
but we're flexible about this.)

**Difficulty**: Medium

**Related issue(s)**: https://github.com/coala/website/issues

***

## Software Metrics for coala

**Possible Mentors:** @fneu, @jayvdb  
**Difficulty:** medium  
**Requirements:** Affinity with coala bears and results  
**Related issues:** https://github.com/coala/coala/issues/759  

### Description

There is more to software quality than linters passing. A wide variety of design principles influence software quality, and some of them can be measured objectively by so-called [software metrics](https://en.wikipedia.org/wiki/Software_metric). coala offers a good base for the implementation or wrapping of algorithms that calculate these metrics from a piece of code. 

The goal of this project proposal should be to implement a variety of software metrics for the most important languages, or even language agnostic if possible. A concept for handling and display of software metrics in coala can be part of the proposal.

### Midterm Milestone

The midterm evaluation will pass only if:

- one kind of software metric/ project statistic can be calculated for one language
- coala can show software metrics/ project statistics in a useful manner
- all code for the above is reviewed and **merged**.

(There are no exceptions. Code has to be merged. Goals can be redefined if they turn out to be unrealistic by the mentor together with the student.)

### Final Milestone

The final evaluation will pass if:

- **three** kinds of software metrics/ project statustics can be calculated for at least **three languages** each.
- two of the languages should be part of the selection: {Python, Java, C-family}.

## Python dead code fixer

**Possible mentor(s)**: @jayvdb

Integrate the [`pyflakes`](https://pypi.python.org/pypi/pyflakes)-enhanced [AST](https://en.wikipedia.org/wiki/Abstract_syntax_tree) into coala so that bears can access it, and

1. create two bear that wrap the flake8 AST plugins [`flake8-future-import`](https://github.com/xZise/flake8-future-import) and [`flake8-string-format`](https://github.com/xZise/flake8-string-format) using the pyflakes-enhanced AST.

2. create a native coala bear that uses the pyflakes-enhanced AST for reporting and auto fixing dead code.  The Python AST is an AST, however it contains a [parse tree](https://en.wikipedia.org/wiki/Parse_tree), and in most cases can be used to ["go backwards"](https://greentreesnakes.readthedocs.io/en/latest/tofrom.html#going-backwards) to generate revised source code using the [`meta`](https://pypi.python.org/pypi/meta) package.  Where the AST does not have sufficient information to be used for generating a new source file, the portions of dead code can be identified using the AST and then removed from the original source file.

**Difficulty**: Medium

## Real-time team communication bridge

Sometimes a project integrates data from outside of the repository, so commit-based-CI alone isnt effective.
New data could cause an error, which isn't noticed until the next code change is proposed, and the build
breaks.  Often a project will decide the build shouldnt break when the data is incorrect during regular
development, and these validations are only enabled during betas and release candidates.

To keep notifications about this errors occurring, regular builds with these checks enabled are necessary.
These problems in imported data need to be distributed to the appropriate team somehow.

A special CI build that fails is one option of notifying the team, but that isnt very informative, especially
for teams that are not developers - they wont appreciate hunting down errors in CI logs.
Ideally a steady stream of new problems are periodically posted to a online team room,
such as IRC, Telegram, slack or gitter.

One example is translations stored in a web service like Pootle.  Translations in Pootle are not committed
automatically.  Also translations can become broken by development, so constant monitoring is needed.
Translation teams typically hang out on a team chat service.

The critical functionality is ensuring that the bot does not regularly repeat the same problem,
unless configured to do so.  It may take a while to find someone who knows how to fix the problem,
or the number of problems may be too large to be regularly listed in the chat room.

**Possible mentor(s)**: @jayvdb

**Difficulty**: Medium

## Integrating Antlr v4 into coala

ANTLR (ANother Tool for Language Recognition) is a powerful parser generator for reading, processing, executing, or translating structured text or binary files. It's widely used to build languages, tools, and frameworks. From a grammar, ANTLR generates a parser that can build parse trees and also generates a listener interface (or visitor) that makes it easy to respond to the recognition of phrases of interest.

Thus ANTLR allows us to create an AST for any programming language we have a grammar for. Having an abstract syntax tree allows us to write advanced algorithms for static analysis. What we are looking for in this project is to have an AST interface within the `Bear` class. Basically, the Bear writer provides a flag which lets them traverse the AST of any language source code they provide.

Hence this project has two targets:

1. Succesful integration of ANTLR into the coala core providing the user with an AST interface when writing a Bear.

2. Writing a basic Bear which tests this functionality using the AST.

[ANTLR](https://github.com/antlr/antlr4)
[ANTLR Grammars](https://github.com/antlr/grammars-v4)

**Possible mentor(s)**: @udayan12167

**Difficulty**: Hard

## Handling languages inside other languages

Right now we handle a single language at once for analysis. If we have a php file, it is inevitable that we'd probably have chunks of html inside a few of them. We probably want some method of finding specific languages inside other languages and handle them accordingly. Like awk inside bash, JSON inside Javascript, etc.

**Possible mentor(s)**: @udayan12167

**Difficulty**: Medium

**Related issue(s)**: https://github.com/coala/coala/issues/1690

## Optimizing Performance

This project involves improving coala's performance by implementing caching strategies. One example is to use git-like approach at file-collection level to not explore directories that haven't been modified. Caching per section can also be implemented so sections without issues don't rerun on all files where issues in other sections occurred.

**Possible Mentors:** @sils, @udayan12167, @adtac

**Difficulty:** medium

**Requirements:** Understanding of the coala core

**Related issues:** https://github.com/coala/coala/issues/2541 
                    https://github.com/coala/coala/issues/2699

# Project Ideas (TRIAGED)