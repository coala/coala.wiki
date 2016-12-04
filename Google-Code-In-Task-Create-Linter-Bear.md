# Create a new coala linter bear

This is a [coala GCI](https://github.com/coala/coala/wiki/Google-Code-In) repeatable task.

## Task

Create a coala linter bear and add it to the coala bears repository.

This activity requires submitting your new bear code to the
[coala/coala-bears](https://github.com/coala/coala-bears/)
repository as a Pull Request, and fixing the code until it is
merged by the coala developers.

## Objective

This task assists participants learn Python and static analysis tools,
and undergo code review by automated tools and by human coala developers.

## Background

This task builds on the beginner task called
[Use coala Advanced](https://github.com/coala/coala/wiki/Google-Code-In-Task-Use-coala-Advanced).

If you have not done the task, you need to do that as a prerequisite for this task.

After completing that task, you should have found some of the files

1. are files not supported by coala, and/or
2. did not confirm to the linter rules.

This task is for the first of those problems.

Your Travis build should be red from the previous task.

## Select a file type

Select a type of file that was either not supported by coala, or
the existing linters to not properly handle the files in the
repository that you selected.

## Select a linter

### Find a missing linter

For the files that were not checked by coala-ci in the task
"Use coala Advanced", including where none of the bears could
be configured to accept the modified repository code, we need
to find a linter that will check the files.

Find a suitable linter that has not been used by coala yet
for the files in the repository you are working on.

There are many lists of linters, such as:

- https://github.com/caramelomartins/awesome-lint
- https://github.com/coala/engagement/issues/59

### Search for an existing issue in the coala-bears repository

`https://github.com/coala/coala-bears/search?q=[lintername]`

If you can find an issue for the linter you wish to add,
skip the next section.

### Create an issue in coala-bears repository

1. Click on [new issue](https://github.com/coala/coala-bears/issues/new)
2. Title: "[Bear Proposal] linter_name"
3. Add and modify the following template body for the issue:

```
Files of type .abc are not linted by any coala bear.

A new bear using linter [linter_name](URL) is needed.

...

````

### Fork the coala-bears repository

...

### Activate Circle CI

To enable Circle CI on your repository:

1. Enable the integration at https://github.com/your_username/your_selected_repository/settings/installations

2. Enable builds for the repository at ...

3. Set the Circle CI Ubuntu version to 12.04 (Precise)

4. Then create a new branch "citest" and push it to GitHub.

You should now have a Circle CI build that is green.

If it is not green, a developer has broken the development version of
coala.  Go to the gitter and scream loudly until someone fixes it.

## Create the linter bear

Follow the [Writing Linter Bears](http://docs.coala.io/en/latest/Developers/Writing_Linter_Bears.html)
guide to create your linter bear.

At the end of this section, your Circle CI build should still be green.

### Send a pull request

...

## Assessment

After your Pull Request is submitted, the coala developers will review it
carefully and either accept or reject your new bear, typically explaining why
it is not acceptable.

The Circle Ci build logs to verify that you followed the steps above.

You may be asked to redo the process if you deviated from the steps above.

## StackExchange

### Related StackOverflow tags

[coala](http://stackoverflow.com/questions/tagged/coala) |
[continuous-integration](http://stackoverflow.com/questions/tagged/continuous-integration) |
[lint](http://stackoverflow.com/questions/tagged/lint) |
[static-analysis](http://stackoverflow.com/questions/tagged/static-analysis) |
[circleci](http://stackoverflow.com/questions/tagged/circleci) |
[bash](http://stackoverflow.com/questions/tagged/bash) |
[docker](http://stackoverflow.com/questions/tagged/docker) |