## Why is Antler slow to start up?

The CUE evaluator can be slow to parse large test packages, however this has
improved with Antler v1.1 / CUE 0.16.1. If you still see a problem with this,
try to reduce your use of disjunctions, or file an issue if it's a problem. See
[CUE Evaluator](Home#cue-evaluator) for more information.

## Why does the plotted Linux delivery rate sometimes look incorrect?

Values from the `tcp_info` struct in Linux may be collected and plotted (when
`TCPInfoInterval` > 0), which includes the TCP delivery rate
(`tcpi_delivery_rate`).  Linux only updates this value when data is actually
transferred, so if there's a halt in the data flow, it will be stuck at the last
calculated value until the data flow resumes.  If this occurs, look for a
problem with data flowing in the network, or for bugs in a qdisc, for example.
