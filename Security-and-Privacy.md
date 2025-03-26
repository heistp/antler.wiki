## Users

Antler may be run either as a regular user (recommended), or root.  In either
case, some commands that Antler executes must be run as root, for example those
that manage network namespaces or change network configuration.

### Running as Regular User

When running Antler as a regular user, `sudo` must be configured to work without
a password, for at least the commands required by the tests.  The simplest way
is to allow all commands by adding a line in either the `sudoers` file, or a
`sudoers.d` drop-in file as follows, where `username` is replaced with the user
Antler is run as:

```
username ALL=(ALL) NOPASSWD: ALL
```

For tighter security, one may allow only the specific commands required, e.g.
those that are needed by the Antler examples:

```
username ALL=(ALL) NOPASSWD: /usr/bin/ip, /usr/bin/tc, /usr/bin/sysctl, /usr/bin/ethtool, /usr/bin/ping, /usr/bin/tcpdump, /usr/bin/modprobe
```

It may be useful to create a new user for running Antler, so that only this user
has the required sudo access.  One may also further restrict the sudo-requiring
commands to specific arguments, but this may become difficult to manage.

By default, any nodes that are started will run as the user that Antler is run
as. The node may also be run as root if required, by setting `Root: true` in the
Local or SSH Launcher config in CUE.

### Running as Root

Although the preferred method is to
[run Antler as a regular user](#running-as-regular-user), Antler may be run as
root using sudo, in which case any system commands that are executed do not
require a call to sudo.

By default, any nodes that are started by Antler when running as root will run
as the user set in SUDO_USER, meaning the user that used sudo to run Antler. The
node may also be run as root if required, by setting `Root: true` in the Local
or SSH Launcher config in CUE.

## Public Servers

When running tests on public networks:

* Set HMAC to true for any tests that will run on public networks.  To enable it
  for all tests, use the CUE `#Test: HMAC: true`.
* Avoid running Antler nodes on public networks as root unless it's absolutely
  necessary.  The `Root` field in `Launcher` defaults to false, and this should
  ideally be left as such for public nodes.

Running Antler in public networks comes with the risk that malicious clients may
attempt to connect to test servers, possibly corrupting the results.
Fortunately, since Antler starts and stops test nodes before and after each
test, the window of opportunity for attacking the server is relatively small.
Also, Antler provides optional HMAC protection for test headers, which makes
it difficult for rogue clients to initiate unauthorized tests, or to perform
on-path manipulation of parameters or data sent from clients to servers.  HMAC
protection does not, however, prevent on-path replay attacks, which may be used
to inject spurious results (although it's unclear what would motivate someone to
perform such an attack).

## Google Charts

[Google Charts](https://developers.google.com/chart) is used for visualizations.
There are no currently known vulnerabilities in Charts, but if privacy is a
concern, users should review
[Security and Privacy in Charts](https://developers.google.com/chart/interactive/docs/security_privacy).
