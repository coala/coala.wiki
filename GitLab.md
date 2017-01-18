GitLab is a code hosting program. https://gitlab.com has the enterprise version, free for all to use. It's basically a self-hostable, full fledged github.

## Questions

I wonder how well done the mattermost integration is and if GitLab plans something like a public mattermost for open source communities - maybe it's worth switching from gitter?

## Why we want GitLab

### GitLab has an awesome integration continuous integration system

Based of Docker, you can basically create your own - very flexible - ci system.

There's also no need to wait for builds, gitlab spawns new workers as needed

**Update:** Seems they plan to limit build minutes. That'll be impractical for us unless they grant us extra which we can't know.

### GitLab has a rebase button

This is easier for newcomers (vs. `git rebase ...`)

## Why we don't want GitLab

- GitLab seems to have a bit of a slower web interface
- GitHub is more popular and has a bigger user base.
- GitLab doesnt have user search by full name, which makes it hard to match GitLab users with GitHub users
- Gitter support is not as good ([auth](https://github.com/gitterHQ/gitter/issues/1429) & [links](https://github.com/gitterHQ/gitter/issues/1445)).
- GitLab seems slower and regularly suffers from performance issues and downtimes
- It looses commit based reviews (https://gitlab.com/gitlab-org/gitlab-ee/issues/1166)
* It lacks rultor support (https://github.com/yegor256/rultor/issues/836)

## Opinions

`@adtac`: I don't really see a significant problem with Github. IMO it's not worth the effort and possible loss of visibility (given that Github is much more popular than Gitlab).

`@jiteshpabla` The cons seem to outweigh the pros by a huge margin. And the popularity of Github is much more as compared to Gitlab (agreeing with `@adtac`).