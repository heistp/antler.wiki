Antler can't be installed with the `go install` command, as it embeds the node
executables into the main executable.  Install Antler as follows:

1. Install [Go](https://go.dev/dl) (1.21 or later required).
1. `mkdir -p ~/go/src/github.com/heistp`
1. `cd ~/go/src/github.com/heistp`
1. `git clone https://github.com/heistp/antler`
1. `cd antler`
1. `make` (builds node binaries, installs antler command)

To run antler, the binary must be in your PATH, or the full path must be
specified.  Typically, you add ~/go/bin to your PATH so you can run binaries
installed by Go.

*Note:* if using sudo and the `secure_path` option is set in /etc/sudoers,
either this must be added to that path, or additional configuration is required.
