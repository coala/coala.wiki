This page describes the first steps to doing a contribution. It is mainly targeted for students seeking to apply for a SoC. If you want to get started, please get in touch with us on https://gitter.im/coala-analyzer/coala. If you have any questions, please do the same.

# Finding out what coala is

Before you even think about doing a SoC on coala you should check if coala is an application you like and you find useful. In short coala is a free framework for language independent static code analysis.

Please do the following steps:
 * Clone the coala repository
 * Read and execute our tutorial: https://github.com/coala-analyzer/coala/blob/master/TUTORIAL.md
 * Maybe use coala in your own project - being a user of what one develops usually helps designing the user interface the right way plus one finds bugs.
 * Read the resources at: https://github.com/coala-analyzer/coala/tree/master/doc/getting_involved
 * Run our tests
 * Optionally join our mailing lists
 * Optionally join our gitter channel: https://gitter.im/coala-analyzer/coala
 * Optionally watch the repository (prepare to get a few emails per day)

If you think we could improve anything on our tutorial or getting started resources, please file a bug for it!

# Prerequisites

 * Basic git knowledge is required. If you don't know about the basic usage of git, please read a tutorial.
 * Advanced git knowledge is useful. Some mandatory information about this is given below.
 * Python knowledge is highly recommended. Programming is done in python. If you don't know python yet, it's still time to get started because python is a very intuitive language.
 * Contact @sils1297 on https://gitter.im/coala-analyzer/coala and give him your github username so you can be added to a coala team to make you assignable to bugs.

# Getting Started

It's time to get started. You can look at the bugs tagged with the `easy` label:

https://github.com/coala-analyzer/coala/issues?q=is%3Aopen+is%3Aissue+label%3Aeasy

Fixing one of those is a good start to learn a bit about how the coala workflows are and what's required to get code into coala. If you decide to work on a bug, please self-assign to it.

## A Little Git Advice

Once you've forked coala, you need to keep it in sync with the coala main repository with `git remote add upstream https://github.com/coala-analyzer/coala`

You can then update your master branch easily with:

```
git checkout master
git pull upstream
```

It is recommended to develop fixes in an own branch so you now can rebase your changes with `git rebase master`.

If you want to edit a batch of patches, try out `git rebase -i master` - its great!

# Showing Off

This section applies probably to every SoC application, not only for coala.

An important part of your application will be the small contributions to the project - before the application. This will require you to work with the team, dive into our code and thus allow us to judge whether you are the most suitable candidate for the project.

It is recommended to submit a fix to at least one bug that is not marked with the `easy` label or get started with some tasks related to your project.

Everything you do is a contribution, not only the work that is landed on master! We are also interested in contributions to other free/open projects.

## Related Work

In order to see even better that you're capable of doing the project, you might want to do some related work.

E.g. if you're working on a GUI, you can work on Mockups or write a very simple prototype application in Gtk to demonstrate your capabilities. If your project is related to another application it's probably best if you fix a few bugs over there too.

# Defining the Project

In the end it is up to you what you want to do during this summer. Our primary goal is that you have fun while getting a few things done. However please make sure the project is GNOME oriented (i.e. something specific to the GNOME platform) since coala is not (yet?) a GNOME application.