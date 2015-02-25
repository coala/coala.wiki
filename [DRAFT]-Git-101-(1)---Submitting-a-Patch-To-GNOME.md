# Introduction

This post tries to do a gentle introduction to git. While it is aimed to **newcomers** its also meant to give a rather **good overview and understanding** about what one can do with git and thus is extensive. It follows the premise: *If you know how a thing works, you can make it do what you want it to.* Please don't be afraid as I'm trying to use **light language** and **many examples** so you can **read fast** through it and understand anyway if I succeed.

At a later point, one may notice that the document is slightly targeted towards GNOME and thus focuses on a per patch reviewed workflow, efficient coding and highest quality commits. Another implication is that I won't explain merges since they are not needed in this kind of workflow. (We'll see later why we do it this way.) GNOME specific facts will be clearly highlighted as such. Some commands may be Linux specific, the git commands should be the same on every OS though.

Feel free to read it if you are a **GSoC** student but also if you are doing **design** or **documentation** and never really got the hang of git. This tutorial is for all of you - don't be scared by its length and believe me, **it pays off**! The only requirement is that you have git installed, know `cd`, `ls` and `mkdir` and something to commit - and who has no digital data!?

A short warning: If you ever really got the hang of git you will not be able to use something else without symptoms of frustration and disappointment - you'll end up writing every document versioned as an excuse to use git.

So go now, grasp a cup of coffee (or a hot chocolate), take your best keyboard and open a terminal beneath this window!

# What's Git for Anyway?

Before we really get started it is important to know what git roughly does. Git is a program that allows you to manage files. To be more specific git allows you to share those files and to define changes on those files. In the end the data git produces is only a bunch of changes.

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

So now we've got the `.git` folder. Since we just created a repository with `git init`, so we can deduce, that this hidden .git directory must in fact *be* the repository!

# Creating a God Commit

So, let's create some content:

```
$ echo 'Hello World!' >> README
$ cat README 
Hello World!
$
```

Since we know, that the .git directory is our repository, we also know that we did not add this file to our repository yet. So how do we do that?

As I've hinted before, our git repository does not contain files but only changes - so how do we make a change out of our file?

The answer lies in (1) `git add` and (2) `git commit` which allow us to (1) specify what files/file changes we want to add to the change and (2) that we want to pack those file changes into a so called commit. Git also offers a helper command so we can see what we already added to our commit: `git status`.

Let's try it out:

```
$ git status
On branch master

Initial commit

Untracked files:
  (use "git add <file>..." to include in what will be committed)

	README

nothing added to commit but untracked files present (use "git add" to track)
$ git add README
$ git status
On branch master

Initial commit

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)

	new file:   README

$
```

Now we'll do something very special in git - creating the first commit.

# TODO LATER

Let's take a look at it, it will never look that sane again!

```
$ cd .git
$ ls -la
total 40
drwxr-xr-x 7 lasse lasse 4096 Feb 25 20:49 ./
drwxr-xr-x 3 lasse lasse 4096 Feb 25 20:45 ../
drwxr-xr-x 2 lasse lasse 4096 Feb 25 20:45 branches/
-rw-r--r-- 1 lasse lasse   92 Feb 25 20:45 config
-rw-r--r-- 1 lasse lasse   73 Feb 25 20:45 description
-rw-r--r-- 1 lasse lasse   23 Feb 25 20:45 HEAD
drwxr-xr-x 2 lasse lasse 4096 Feb 25 20:45 hooks/
drwxr-xr-x 2 lasse lasse 4096 Feb 25 20:45 info/
drwxr-xr-x 4 lasse lasse 4096 Feb 25 20:45 objects/
drwxr-xr-x 4 lasse lasse 4096 Feb 25 20:45 refs/
$
```

That doesn't look so frightening, does it?

Cool!

Now let's look into it further to get to know what it is a bit more. I will try to cover only the important parts here, if you're interested even deeper, you can try DuckDuckGo or take a look at this: http://git-scm.com/docs/gitrepository-layout

