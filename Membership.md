Every contributor with write access to the coala-analyzer repositories is a full member of the coala group.
With this membership the contributor gets some abilities.
To get write access the member must agree to the conditions at
<https://github.com/coala-analyzer/coala/wiki/Membership-Agreement>.

# Including New Members

If you think a contributor might be helped with a membership and he is trustworthy, any current member
may vouch for him. If two members vouch for a contributor, he will be given write access. However,
if somebody disagrees with this judgement he can speak up and the terms declared in **Conflict Resolution**
apply if no agreement can be made between the parties directly.

Because of some scary technical circumstances only @sils1297, @fneu, @AbdealiJK and @Makman2 can promote
people. They don't have special rights as a member though.

# Conflict Resolution

In case of any conflict where no agreement between the parties (possibly two members) is possible,
the conflict can be put up for a vote. A decision is then possible if more than 50% of
all members decide for one party.

# Advantages

Members may receive financial help from funds available to coala for conferences.

Members are also encouraged to register on https://liberapay.com/coala/ and take a cut when (if) any donations are coming in.

You will get an @coala.io email address. To configure it with your mailbox or e.g. get your mails right into GMail or any local mail client consult [this page](https://yandex.com/support/mail/mail-clients.xml). Use the full email address as username.

You can login at https://mail.yandex.com/?pdd_domain=coala.io .

# Misc

We'd love it if you look at
[Pending Pull Requests on GitHub](https://github.com/pulls?utf8=%E2%9C%93&q=is%3Aopen+is%3Apr+user%3Acoala-analyzer+label%3A%22process%2Fpending+review%22) and [Pending Pull Requests on GitLab](https://gitlab.com/groups/coala/merge_requests) from time to time :).

# Userscript to unsubscribe from repos on access grant

Add this to [Tampermonkey](https://tampermonkey.net/) and load the subscription pages from the email if you want to unsubscribe from the repos.

```javascript
// ==UserScript==
// @name         Thanks Lasse
// @author       ChauffeR
// @match        https://github.com/coala-analyzer/*/subscription
// @require      https://code.jquery.com/jquery-3.1.0.min.js
// ==/UserScript==

(function() {
    'use strict';
    $('#do_included').prop('checked', true);
})();
```