# Introduction

This post tries to do a gentle introduction to git. While it is aimed to newcomers its also meant to give a rather good overview and understanding about what one can do with git and thus is extensive.

The document is slightly targeted towards GNOME and thus focuses on a per patch reviewed workflow, efficient coding and highest quality commits. Another implication is that I won't explain merges since they are not needed in this kind of workflow. (We'll see later why we do it this way.) GNOME specific facts will be clearly highlighted as such. Some commands may be Linux specific, the git commands should be the same on every OS though.

Feel free to read it also if you are doing design or documentation and never really got the hang of git. This tutorial is for all of you - don't be scared by its length and believe me, **it pays off**! The only requirement is that you have git installed, know `cd`, `ls` and `mkdir` and something to commit - and who has no digital data!?

A short warning: If you ever really got the hang of git you will not be able to use something else without symptoms of frustration and disappointment - you'll end up writing every document versioned as an excuse to use git.

# Create a Repository

So, lets get started - with nothing. Let's make an empty directory. You can do that from your usual terminal:

```
$ mkdir git-tutorial
$ cd git-tutorial
$ ls -a
./  ../
$
```

So, lets do the first git command here:

```
$ git init
Initialized empty Git repository in /home/lasse/prog/git-tutorial/.git/
$ ls -a
./  ../  .git/
$
```

So now we've got the `.git` folder. Let's take a look at it, it will never look that sane again!