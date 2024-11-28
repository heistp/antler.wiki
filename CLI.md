Antler's command line interface (CLI) is used to perform all operations on test
projects.  See [Configuration](#Configuration) for info on project
configuration.

> [!NOTE]
> Each of the `antler` commands must be run in the project's directory.

## Creating a Sample Project (antler init)

The `antler init` command creates a sample project that's ready for use.  See
[Quick Start](Configuration#quick-start) for more info on the project that the
`init` command creates.

> [!NOTE]
> `antler init` must be run in an empty directory, and the name of the directory
> is used for the CUE package name.

## Checking Configuration (antler vet)

The `antler vet` command parses the CUE configuration, and may be used to
validate the syntax before running Tests.  If the project is OK, nothing is
emitted and `antler` exits with status 0.  If there is an error, it's emitted,
and `antler` exits with a nonzero status code.

## Listing Tests (antler list)

The `antler list` command lists the Tests in a project.  By default, all Tests
are listed, but [filter arguments](#filter-arguments) may be used to restrict
the listed Tests.  This may be used to determine which Tests would be run when
supplying the same arguments to the `run` command.

## Running Tests (antler run)

The `antler run` command runs Tests.  Without any arguments, `run` does
an incremental test run, meaning it runs:

* Tests that have not been run before (includes new or renamed Tests)
* Tests that ran before but ended in an error

Any Tests that were not run will have their results symlinked from a prior run
(if available).  That way, the latest result directory always contains results
from all Tests that were run.

[Filter arguments](#filter-arguments) may be supplied to select specific Tests
to run/re-run, or all Tests may be run using `antler run -a`.

## Running Reports (antler report)

## HTTP Server (antler server)

## Filter Arguments

Filter arguments may be supplied to the `list`, `run` and `report` commands.
Each filter argument may be either a single regex pattern matching the value of
any ID field, or a string in the form key=value, where key and value are
separate patterns that must match both a Test ID key and value for it to be
accepted.  Multiple filters are combined together with a logical AND.

Example 1: `antler list cubic`

Example 2: `antler list qdisc=codel rtt='(20ms|40ms)'`
