## Installation

1. Install [Go](https://go.dev/dl) (1.21 or later required)
1. `mkdir -p ~/go/src/github.com/heistp && cd $_`
1. `git clone https://github.com/heistp/antler`
1. `cd antler`
1. `make` (builds node binaries, installs antler command)

To run antler, the binary must be in your PATH, or the full path must be
specified.  Typically, you add ~/go/bin to your PATH so you can run binaries
installed by Go.

*Note:* if using sudo and the `secure_path` option is set in /etc/sudoers,
a symlink to antler may be created in /usr/local/bin, e.g.
`sudo ln -s /home/user/go/bin/antler /usr/local/bin`.

## Quick Start

TODO
