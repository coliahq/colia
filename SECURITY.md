# Security

**Please do not report a security problem in a public issue.**

Report it privately on GitHub: **Security** → **Report a vulnerability**
(<https://github.com/coliahq/colia/security/advisories/new>). Only the people who work on Colia see it.

Anything else that breaks belongs in an [issue](https://github.com/coliahq/colia/issues).

Say what you found, how to make it happen, what somebody could do with it, and which version and system you saw it on
(`colia --version`). Leave real keys, tokens and private files out.

We fix problems in the latest version only. There is no bounty and no promised time for an answer. If you want to be
named when the fix goes out, say so.

This covers everything Colia releases from this repository: the daemon, the `colia` command, the phone page and the
official builds, the Mac app included.

## What is not a vulnerability

- Colia is not a sandbox. The agents it starts run with your account's rights.
- `colia web lan on` opens the phone page over plain HTTP. Anyone on that network could take over the computer, so
  turn it on only on a network that is yours. It is off unless you turn it on.

A way around what Colia does keep apart is a vulnerability: an agent reaching a project it was not allowed into, or
somebody who has not paired a device reading or steering anything through the phone page.
