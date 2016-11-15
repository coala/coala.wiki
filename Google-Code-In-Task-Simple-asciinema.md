# Create a Simple asciinema

This is a [coala GCI](https://github.com/coala/coala/wiki/Google-Code-In) repeatable "easy" task.

**If you use windows, this task may get [very complicated](https://github.com/asciinema/asciinema/issues/150). We recommend to start with something else or to get a linux system for this task if possible.**

## Task

You will have to setup and install coala so that you can run code analysis with coala. You will pick a coala bear (a code analysis routine in coala), run it on sample code and create an [asciinema](https://asciinema.org/).

Here's an example of a bear that already has an asciinema: <https://github.com/coala/bear-docs/blob/master/docs/CSecurityBear.rst#demo>.

## Objective

This task assists participants to learn about running code analysis and making an asciinema, thus documenting how it works. They will also learn about working with issues in an open source project.

## Background

coala provides a lot of analysis functionality. It is very useful if users can see it in action before having to install coala on their own.

## Selecting a Bear
You can select any bear which is missing an asciinema. You will find all the bears in the [coala-bears repository](http://github.com/coala/coala-bears/). If you want to know if a bear has an asciinema or not, search for `ASCIINEMA_URL` in the bear's source code. For example, [Vulture bear](https://github.com/coala/coala-bears/blob/master/bears/python/VultureBear.py) has an [asciinema](https://github.com/coala/coala-bears/blob/master/bears/python/VultureBear.py#L19) while [Radon bear](https://github.com/coala/coala-bears/blob/master/bears/python/RadonBear.py) does not have an asciinema.
## Installing asciinema, coala and All Dependencies

### Installing coala & coala-bears
Follow our guide on [Installing coala](http://docs.coala.io/en/latest/Users/Install.html).
### Installing asciinema
Follow asciinema's [Installation Guide](https://asciinema.org/docs/installation) to install asciinema on your operating system.
### Installing dependencies
Few of the bears need additional dependencies to be installed. For example, [CSecurityBear](https://github.com/coala/coala-bears/blob/master/bears/c_languages/CSecurityBear.py) needs [flawfinder](https://github.com/coala/coala-bears/blob/master/bears/c_languages/CSecurityBear.py#L28). Try searching on how to install these dependencies on your operating system. There will be installation guides available online.

If you have any trouble while installing these dependencies, please contact us at [coala.io/chat](https://coala.io/chat).
## Making the asciinema
Check out asciinema's guide on [Getting started](https://asciinema.org/docs/getting-started) and [Usage](https://asciinema.org/docs/usage). Follow their guides to record an asciinema for the coala bears missing an asciinema.
#### Expectations:
  Your asciinema should cover the following criteria:
* Should show the file on which the bear is run
* Should show the results of running the bear on the test file