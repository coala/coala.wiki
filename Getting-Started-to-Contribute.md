This page describes the first steps to doing a contribution. If you want to get started, please get in touch with us on https://gitter.im/coala-analyzer/coala while you read this document.

# Finding out what coala is

We recommend you to check if coala is an application you like and find useful so you can get the most fun out of your contribution. In short coala is a free framework for language independent static code analysis.

Please do the following steps:

 * Clone the coala repository
 * Read and execute our tutorial: http://coala.readthedocs.org/en/latest/Users/Tutorials/Tutorial.html
 * Maybe use coala in your own project - being a user of what one develops usually helps designing the user interface the right way plus one finds bugs.
 * Take a look at the available resources at docs.coala-analyzer.org.
 * Run our tests
 * Join our gitter channel: https://gitter.im/coala-analyzer/coala
 * Optionally join our mailing lists
 * Optionally watch the repository (prepare to get a few emails per day)

If you think we could improve anything on our tutorial or getting started resources, please file a bug for it!

# Prerequisites

 * Basic git knowledge is required. If you don't know about the basic usage of git, please read a tutorial. We don't have the manpower to show people what a commit is.
 * Advanced git knowledge is useful. If you are missing stuff we'll guide you to it - don't be afraid!
 * Python knowledge is highly recommended. Programming is done in python. If you don't know python yet, it's still time to get started because python is a very intuitive language.
 * Contact @sils1297 on https://gitter.im/coala-analyzer/coala and give him your github username so you can be added to a coala team to make you assignable to bugs.

# Getting Started

It's time to get started. You can look at the bugs tagged with the `difficulty/newcomer` label:

https://github.com/issues?utf8=%E2%9C%93&q=is%3Aopen+is%3Aissue+user%3Acoala-analyzer+label%3Adifficulty%2Fnewcomer

Fixing one of those is a good start to learn a bit about how the coala workflows are and what's required to get code into coala. If you decide to work on a bug, please self-assign to it or ask for being assigned.

## A Little Git Advice

First, you need to fork the coala main repository. Then, clone the forked repository to your local machine.

```
git clone https://github.com/<where-you-forked>/coala.git
```

This clone is where you'll be making your changes.
With this done, you'll need to keep it in sync with the coala main repository. To do this, you can first add the main repository as a "remote".

```
git remote add upstream https://github.com/coala-analyzer/coala.git
```
Then you can fetch all the branches from the upstream repository.

```
git fetch upstream
```
You can then update your master branch easily with:

```
git checkout master
git rebase upstream/master
```
`rebase` makes it so that any commits of yours that aren't already in `upstream/master` are replayed on top of the branch.

It is recommended to develop fixes in an own branch. So, the workflow will look something like this:

```
# Create branch for your fix
git branch <branch-name>

# Checkout into that branch 
git checkout <branch-name>

# Make desired changes

# Rebase 
git rebase upstream/master
```

If you want to edit a batch of patches, try out `git rebase -i master` - its great!

### Troubleshooting

**How to edit commit message after pushing to remote?**

Use `git commit --amend` to edit your previous commit message and then force-push using the `-f` parameter (short for `--force`).

e.g. `git push origin fix-branch -f`

**How to remove merge commit?**

To maintain a clean and meaningful commit history we don't want the merge commits. If you end up with a merge commits use `git rebase upstream/master` and then force-push using the `-f` parameter (short for `--force`).

# Showing Off

This section applies probably to applicants for a summer of code or a thesis together with coala.

An important part of your application will be the small contributions to the project - before the application. This will require you to work with the team, dive into our code and thus allow us to judge whether you are the most suitable candidate for the project.

It is recommended to submit a fix to at least one bug that is not marked with the `difficulty/newcomer` or `difficulty/low` label or get started with some tasks related to your project. If you did not submit any code, we cannot judge your ability to complete the summer of code and cannot consider your application.

Everything you do is a contribution, not only the work that is landed on master! We are also interested in contributions to other free/open projects.

## Related Work

In order to see even better that you're capable of doing the project, you might want to do some related work.

E.g. if you're working on a GUI, you can work on Mockups or write a very simple prototype application in Gtk to demonstrate your capabilities. If your project is related to another application it's probably best if you fix a few bugs over there too.

## Defining the Project

In the end it is up to you what you want to do during this summer. Our primary goal is that you have fun while getting a few things done.