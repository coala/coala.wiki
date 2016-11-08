# Use coala CI on a popular GitHub repository

This is a GCI repeatable task.

## Task

Use coala CI on a popular GitHub project using a Docker image on Travis CI,
and report the results to the coala developers.

This activity is done entirely in your own repositories, and does not involve
interacting with other OSS projects.

Do NOT submit any changes to another OSS project.
There is a separate GCI task for submitting your changes to other OSS projects,
*after* a coala developer has reviewed and accepted your work for this task.

## Objective

This task assists participants learn about
[linting](https://en.wikipedia.org/wiki/Lint_(software)) and 
[Continuous Integration](https://en.wikipedia.org/wiki/Continuous_integration).

## Background

[Travis CI](https://en.wikipedia.org/wiki/Travis_CI) runs jobs for each commit
in a GitHub repository according to a `.travis.yml` configuration file,
typically used to ensure that every commit is acceptable.

Travis CI can run a [Docker](https://en.wikipedia.org/wiki/Docker_(software)),
which is a pre-built system image containing pre-configured applications.
coala provides a Docker that includes most of the dependencies already installed
so that coala can check most files.

## Select a project

### Select a GitHub repository

Find a GitHub repository with more than [100 stars](https://github.com/search?o=desc&q=stars%3A%3E%3D100&ref=searchresults&s=updated&type=Repositories&utf8=%E2%9C%93)
that does not use any Continuous Integration, and has a ''merged''
[Pull Request](https://help.github.com/articles/about-pull-requests/)
in the last month.

Travis CI is not the only Continuous Integration (CI) provider on GitHub.

To check whether a repository is using any Continuous Integration, click
"Commits" on the front page of the GitHub repository in Desktop mode
(it is not visible on the mobile mode).

Beside each commit, there may be an orange, red or green indicator,
which informs the reader that a CI routine is in progress, failed or succeeded,
respectively.

If there is no indicator, the repository does not have any CI.

For example, [coala/coala](https://github.com/coala/coala/commits/master)
does have these indicators, while the
[linux kernel](https://github.com/torvalds/linux/commits/master) does not.

To check if a repository has a merged Pull Request in the last month, click
on "Pull Requests" on the front page of the GitHub repository in Desktop mode
(it is not visible on the mobile mode), and in the text box change
`is:pr is:open` to `is:merged` and press the
[Enter key](https://en.wikipedia.org/wiki/Enter_key).

For example, the linux kernel repository's last
[merged pull request](https://github.com/torvalds/linux/pulls?q=is%3Amerged)
was 22 April 2014 so it is not eligible for this task.

This task is limited to only repositories with recently merged pull requests
as there are many repositories on GitHub that are a mirror, and the real
development occurs somewhere else, or the owner of the repository is not
active any more and may ignore your contribution to their project. 

### Register your GitHub repository

Only one GCI participant may do this task on any repository.
This is to avoid duplicated and wasted effort by GCI participants.

To prevent multiple participants doing this task on the same repository,
before continuing each participant must record the repository they have
selected in
[a google spreadsheet](https://docs.google.com/spreadsheets/d/1qMUsupzK30MaM79Jnq8N9ZitZgG2g7ae08Q-f8ExTDQ/edit).

First search in that spreadsheet that nobody has selected your repository.
If nobody has used it, add a row and fill in the first two columns only,
recording your username and your selected repository.

The Google Spreadsheet will automatically save within a few seconds,
and you can continue.  And then other participants will know to avoid
the repository that you have selected for this task.

### Fork the repository

On the repository that you have selected, click the
[fork](https://help.github.com/articles/fork-a-repo/) button.
![](https://help.github.com/assets/images/help/repository/fork_button.jpg)

You should be redirected to your own copy of the same repository on GitHub,
with a URL like `https://github.com/your_username/your_selected_repository`

### Activate Travis CI

Log into https://travis-ci.org/ using your GitHub account.

To enable Travis CI on your repository, click Activate builds for the
repository at `https://travis-ci.org/your_username/your_selected_repository`.

Then create a new branch "citest" and push it to GitHub, which will trigger
a new build.  This build will fail unless the project is a Ruby project,
as the default Travis CI configuration only works for Ruby projects.

## Run coala-ci

### Create .coafile

***This can be automated with https://github.com/coala/coala-quickstart/issues/39 ***

Manually create a `.coafile` with one section for each file type in the
repository. (add more info here)

Test this on your machine using `coala-ci`.

It is very likely that you do not have all the dependencies on your computer,
so coala-ci will skip those unavailable checks.

### Create .travis.yml

Copy the configuration to use the coala Docker with Travis from the
[documentation](http://coala.readthedocs.io/en/latest/Users/Docker_Image.html)
into a new file `.travis.yml`.

### Start your first coala CI build

Create a new branch called 'coala-ci', and add your files
`.coafile` and `.travis.yml` to this branch.

Then commit the two files with the commit message:

   Adds Travis CI using coala CI Docker

   coala CI provides linting for many file types.

Push the commit to your GitHub fork, which will trigger a new Travis build
using coala CI.

### Report initial findings

Create a wiki page called "Report" in your fork of the selected repository,
and copy the following template into the page and then fill in the answers:

```
# Initial findings

<link to the latest Travis build>

Status: Green or Red

## File types

Which file types did you enable linting? e.g. .yml, .md, .rst, .js, .css, .json, .csv, .py, .rb, .java

Which file types are not supported? .pas

Which file types had errors? ...

## Errors

<paste the section of the build log which shows the linting errors>

```

### Auto-fixing errors

If your Travis CI build is 'green', you can skip this section, and the next section.

Create a new branch called 'dnm-coala-ci-auto-fixes', and change the `.travis.yml`
from `coala-ci` to `coala-ci --apply-patches; git diff`, and commit using the
commit message:

   [DNM] Activates coala CI --apply-patches

   Do not merge.
   This shows the potential auto-fixes in the Travis CI build log.

Push the commit to GitHub, to trigger another Travis CI build.

Load the Travis build log, and extract the patch files printed in the Travis log
by the `git diff -w` command.

### Auto-fixed results

Paste the extracted patch into your wiki page.

Create a new section of your wiki page called "Auto-fixes", and paste the extracted
patch under the new section.

Update your wiki page to briefly describe the problems that were automatically
fixed.

Also try to record the types of problems encountered.

Apply this patch to your repository, restore the previous `.travis.yml`,
commit and push the commit to GitHub.  You can do the restore wit the
following command:

```
$ git ....
```


## Assessment

The mentors will read your report, and check your branches on GitHub, and
the Travis build logs to verify that you followed the steps above.

You may be asked to redo the process if you deviated from the steps above.

## StackExchange

### Related StackOverflow tags

- [docker](http://stackoverflow.com/questions/tagged/docker)
- [travis-ci](http://stackoverflow.com/questions/tagged/travis-ci)
- [bash](http://stackoverflow.com/questions/tagged/bash)