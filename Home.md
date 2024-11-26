## Why Antler?

In running tests with existing tools, I found that the job for congestion
control work tends to be time consuming and error prone, as it involves more
than just generating traffic and emitting stats, including:

* setting up and tearing down test environments
* orchestrating actions across multiple nodes
* running multiple tests with varied parameter combinations
* re-running only some tests while retaining prior results
* running external tools to gather pcaps or other data
* gathering results from multiple nodes into a single source of truth
* emitting results in different formats for consumption
* saving results non-destructively so prior work isn't lost
* making results available on the web
* configuring all of the above in a common way, to avoid mistakes

Antler is an attempt to address the above. The test environment is set up and
torn down before and after each test, preventing configuration mistakes and
"config bleed" from run to run. The test nodes are auto-installed and
uninstalled before and after each test, preventing version mismatch and
dependency problems. Tests are orchestrated using a hierarchy of serial and
parallel actions that can be coordinated over the control connections to each
node. Results, logs and data from all the nodes are gathered into a single data
stream, saved non-destructively, and processed in a report pipeline to produce
the output. Partial test runs allow re-running only some tests, while hard
linking results from prior runs so a complete result tree is always available.
Results may be published using an internal, embedded web server. Finally, all of
the configuration is done using [CUE](https://cuelang.org/), a data language
that helps avoid config mistakes and duplication.

## Features

## Caveats

### CUE

### Visualization

### UDP Latency Accuracy Limits
