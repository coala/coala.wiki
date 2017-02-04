# FOSDEM 2017

## Take a look at's

- http://www.flycheck.org/en/latest/ *emacs integration*
- Gnu Geeks (https://www.gnu.org/software/guix/)? *universal package management*

## [Talk] Continuous integration at a distribution level

martin.pitt@ubuntu.com

- old(break/freeze/fix) lost a lot of feedback, nobody used dev build
- feature freeze -> stuff got tossed in and not finished
- thus move to rolling release and have everything tested, stable and working
  at all times

### Motivation

- devs of sf are responsible for testing sf
- put tests for source pkg in source pkg
- trigger tests when pkg or dep is upgraded

- look at dep8 (debian enhancement proposal 8)
- look at autopkgtest (programm they use to test)
- look at qemu (sounded like dockerish)
- look at xenial(maybe linked to qemu)

### Gating

- stage new proposals into proposed(broken by definition),
  migration(tests are run here), devel(in theory this is stable)
- proposed migration (test request)-> RabbitMQ + AMQP server
  (worker/test result)-> Swift object store (result.tar)->
  result browser(web ui)

### Upstream integration

- ideally get your tests into upstream so they test and don't break

### QA

- 