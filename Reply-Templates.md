# For Maintainers

## Commit Message Needs Work

```
Hi,

it seems that your commit message doesn't contain enough information. Don't worry, most people don't know about good commit messages when they join us, including very experienced developers :) Standards vary from project to project.

The most important part is the first line of your commit message - maintainers will use it to read through a large number of commits and thus it's important that it's short but most importantly concise. I'd heartily recommend reading http://coala.readthedocs.io/en/latest/Getting_Involved/Writing_Good_Commits.html !

To change your message you just use `git commit --amend` and then `git push --force` the new commit to replace the old one.

If you're just looking to fix an issue very quickly and not interested in contributing to coala, we can fix up the message for you - just tell us :).

Cheers!
```

## Please Rebase

    Hi,

    it looks like your PR is out of date and needs a rebase. [This page](http://coala.readthedocs.org/en/latest/Users/Tutorials/Git_Help.html) may help you to get started on this. (*Do not press the update branch button. It's evil.*)

    Add the original coala repository as a remote:

    ```
    git remote add upstream https://github.com/coala-analyzer/coala.git
    ```

    Then go to your branch and rebase it onto our master:

    ```
    git checkout <yourbranch>
    git fetch upstream
    git rebase --interactive upstream/master
    ```

    Now push it up. You will need to do a force push because you change history here (do not do this on master branches :)):

    ```
    git push --force
    ```

    Ping us on [our gitter channel](https://gitter.im/coala-analyzer/coala) if you need help!

## Do You Need Help

```
Hi,

do you need help figuring this out? We're all happy to help you on [our gitter channel](https://gitter.im/coala-analyzer/coala), just drop by and ask us anything :)
```

## Missing Newline Before EOF

```
Hi,

it looks like you're missing a railing newline before the end of the file here. [This article](http://stackoverflow.com/a/5813359/3212182) has more information about this issue.
```

# For Admins

## Community Invitation's Out

```
Hi! Welcome to our community and thank you for your interest!

I have sent you an invitation to join our community. This is needed so we can coordinate tasks with you and make sure no two persons are working on the same thing. If you can't find the mail, you should be able to join us at http://github.com/coala-analyzer/!

We'd love to be able to help you when problems occur. Just join us on [our gitter channel](https://gitter.im/coala-analyzer/coala) and tell us about them :)
```