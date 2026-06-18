Antler's command line interface (CLI) is used to perform all operations on test
projects.  See [Configuration](#Configuration) for info on project
configuration.  See also [Security and Privacy](Security-and-Privacy) for info
on running Antler as root vs a regular user.

> [!NOTE]
> Each of the `antler` commands must be run in the project's directory. 

## Creating a Sample Project (antler init)

The `antler init` command creates a sample project that's ready for use.  See
[Quick Start](Configuration#quick-start) for more info on the project that the
`init` command creates.  `antler init` must be run in an empty directory, and
the name of the directory is used as the CUE package name.

## Checking Configuration (antler vet)

The `antler vet` command parses the CUE configuration, and may be used to
validate the syntax before running tests.  If the project is OK, nothing is
emitted and `antler` exits with status 0.  If there is an error, it's emitted,
and `antler` exits with a nonzero status code.

## Listing Tests (antler list)

The `antler list` command lists the tests in a project.  By default, all tests
are listed, but [filter arguments](#filter-arguments) may be used to restrict
the listed tests.  This may be used to determine which tests **would** be run
when supplying the same arguments to the `run` command.

## Running Tests (antler run)

The `antler run` command runs tests.  Without any arguments, `run` does
an incremental test run, meaning it runs:

* Tests that have not been run before (includes new or renamed tests)
* Tests that ran before but ended in an error

Any tests that were already run before will have their results hard linked from
a prior run.  That way, the latest result directory always contains results for
all tests that were run.

[Filter arguments](#filter-arguments) may be supplied to select specific tests
to run/re-run, or all tests may be run using `antler run -a`.

## Running Reports (antler report)

The `antler report` command may be used to re-run reports, without having to
take the time to re-run the associated tests, making it faster to make changes
that only affect the [Reports](Configuration#reports) configuration.  It takes
no arguments, and always re-runs all reports.

If a report generates an output file with exactly the same contents as a prior
version, it is hard linked to the prior version to reduce disk usage.

## Listing Results (antler results)

The `antler results` command lists the results directories.

## Logs (antler log)

The `antler log` command emits log entries from .gob files, or directories of
.gob files, sorted by time.

## Removing Results (antler remove)

The `antler remove` command removes results directories by name, and re-links
the latest symlink as necessary. Use the `results` command to list the results
directories. If you give the name of the latest symlink ("latest" by default),
then the latest result is removed. The `-n` flag may be used to see what results
**would** be removed before going through with the removal.

## HTTP Server (antler server)

The `antler server` command runs a web server that serves the project's results
directory as static content.  By default, it listens on port 8080, but this can
be changed in the [Server](Configuration#server) configuration.

## Filter Arguments

Filter arguments may be supplied to the `list`, `run` and `report` commands.
Each filter argument may be either a single regex pattern matching the value of
any `ID` field, or a string in the form `key=value`, where `key` and `value` are
separate patterns that must match both a test ID's key and value for it to be
accepted.  Multiple filters are combined together with a logical AND.

Example 1: `antler list cubic`

Example 2: `antler list qdisc=codel rtt='(20ms|40ms)'`
