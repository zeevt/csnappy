# Security policy

**If it looks like a security issue, we treat it as one.**

No input should make csnappy crash, hang, or read or write outside its
buffers, on any platform. Nor should it quietly accept malformed data. If
you find something that does, please report it privately through
[Report a vulnerability](https://github.com/Sereal/csnappy/security/advisories/new)
on the repository's Security tab.

You don't need to show that it can be exploited. Rare platforms, unusual
build options and bugs that seem harmless all count. We fix confirmed
issues in the latest release and publish an advisory naming the affected
versions and builds.
