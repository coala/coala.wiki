# Introduction

This post tries to do a gentle introduction to git. While it is aimed to **newcomers** its also meant to give a rather **good overview and understanding** about what one can do with git and thus is extensive. It follows the premise:

> If you know how a thing works, you can make it do what you want it to.

Please don't be afraid as I'm trying to use **light language** and **many examples** so you can **read fast** through it and understand anyway if I succeed. I'm also trying to **highlight important things** at least for long texts to ease reading a bit more.

This tutorial is meant for everyone willing to learn git - it does not matter if you are a **developer** who never really got the hang of it or a **student** wanting to learn. Even if you are doing non coding tasks like **design** or **documentation** git can be a gift from heaven. This tutorial is **for everyone** - don't be scared by its length and believe me, **it pays off**! The only **requirement** is that you have **git installed**, know `cd`, `ls` and `mkdir` and **have something to commit** - and who doesn't have any digital data!?

A short warning: If you ever really got the hang of git you will not be able to **use something else** without symptoms of **frustration and disappointment** - you'll end up writing every document versioned as an excuse to use git.

A warning for windows users: you may need to use equivalent commands to some basic UNIX utilities or just install them with git. (Installer provides an option for that.)

A warning for GUI users: **Don't use your GUI**. Be it the GitHub App or SourceTree or something else - they usually try to make things more abstract for us, thus they hinder us from understanding git and we can then not make git do what we want. Being able to communicate **directly** with git is a great thing and really bumps **productivity**!

I wrote this tutorial to the best of my knowledge and experience, if you spot an error, be sure to drop me a message!

So go now, grasp a cup of coffee (or any other drink), take your best keyboard and open a terminal beneath this window!

# What's Git for Anyway?

Before we really get started it is important to know what git roughly does: git is a program that allows you to **manage files**. To be more specific git allows you to **define changes on files**. In the end your repository is just a **bunch of changes** that may be related to each other.

# Setting Up Git

Before we can continue we'll have to set up a few tiny things for git. For this we will use the `git config --global` command which simply **stores** a **key value pair** into your **user-global git configuration file**.

## WHOAMI

Let's tell git who we are! This is pretty straightforward:

```
$ git config --global user.name "John Doe"
$ git config --global user.email johndoe@example.com
```

This makes git store values for "name" and "email" within the "user" section of the gitconfig.

## Editor

For some operations git will give you an editor so you can enter needed data. This editor is vim by default. Some people think vim is great (vim *is* great!), some do not. If you belong to the latter group or don't know what vim is and how to operate it, let's change the editor:

```
$ # Take an editor of your choice instead of nano
$ git config --global core.editor nano 
```

Please make sure that the command you give to git always starts as an own process and ends only when you finished editing the file. (Some editors might detect running processes, pass the filename to them and exit immediately. Use `-s` argument for gedit, `--wait` argument for sublime.) Please don't use notepad on windows, this program is a perfect example of a text editor which is too dumb to show text unless the text is written by itself.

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

So now we've got the `.git` folder. Since we just created a repository with `git init`, so we can deduce, that this **.git directory must in fact be the repository**!

# Creating a God Commit

So, let's create some content we can manage with git:

```
$ echo 'Hello World!' >> README
$ cat README 
Hello World!
$
```

Since we know, that the .git directory is our repository, we also know that **we did not add this file to our repository** yet. So how do we do that?

As I've hinted before, our git repository **does not contain files** but only **changes** - so how do we make a change out of our file?

The answer lies in (1) `git add` and (2) `git commit` which allow us to (1) specify what files/file changes we want to add to the change and (2) that we want to pack those file changes into a so called **commit**. Git also offers a helper command so we can see what will be added to our commit: `git status`.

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

So obviously with `git add` we can **stage** files.

Now we'll do something very special in git - **creating the first commit**! (We'll pass the `-v` argument to get a bit more info from git on what we're doing.)

```
$ git commit -v
```

You should now get your editor with contents similar to this:

```

# Please enter the commit message for your changes. Lines starting
# with '#' will be ignored, and an empty message aborts the commit.
# On branch master
#
# Initial commit
#
# Changes to be committed:
#   new file:   README
#
# ------------------------ >8 ------------------------
# Do not touch the line above.
# Everything below will be removed.
diff --git a/README b/README
new file mode 100644
index 0000000..c57eff5
--- /dev/null
+++ b/README
@@ -0,0 +1 @@
+Hello World!
```

Since we're about to create a change, git asks us for a **description**. (Note: Git actually allows to create commits without a description with a special argument. This is not recommended for productive collaborative work!)

Since we passed the `-v` parameter, git also shows us below what will be included in our change. We'll look at this later.

**Commit messages** are usually written in **present tense** and should follow certain guidelines. We'll come to this later.

So, let's enter: `Add README` as our commit message, save and exit the editor.

Now, let's take a look at what we've created, `git show` is the command that shows us the most recent commit:

```
$ git show
commit ec6c903a0a18960cd73df18897e56738c4c6bb51
Author: Lasse Schuirmann <lasse.schuirmann@gmail.com>
Date:   Fri Feb 27 14:12:01 2015 +0100

    Add README

diff --git a/README b/README
new file mode 100644
index 0000000..980a0d5
--- /dev/null
+++ b/README
@@ -0,0 +1 @@
+Hello World!
```

So what do we see here:

 * It seems that commits have an **ID**, in this case `ec6c903a0a18960cd73df18897e56738c4c6bb51`.
 * Commits also have an **author** and a **creation date**.
 * Of course they hold the **message** we wrote and **changes** to some files.

What we see below the `diff ...` line is obviously the change. Let's take a look at it: since git can only describe changes, it takes `/dev/null` (which is a bit special, kind of an empty file), "renames" it to `README` and fills it with our contents.

This is the reason why I called this initial commit a **god commit**: It exists purely on it's own, has no relations to any other commit (yet) and creates a file out of nothing.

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

