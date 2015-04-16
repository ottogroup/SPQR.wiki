The SPQR framework relies on two different server node types: 
* Processing Node
* [Resource Manager](Resource Manager)

The first one handles all computation jobs executed from within previously instantiated [micro pipelines](https://github.com/ottogroup/SPQR/wiki/Micro-Pipeline). The latter keeps track of all SPQR cluster nodes (processing nodes) and pipelines distributed among those nodes.

This wiki page focuses on the processing node and its internals. 

## Operation Mode
The processing node supports two different operation modes:

* [cluster mode](https://github.com/ottogroup/SPQR/wiki/Cluster-Runtime-Mode)
* [local/standalone mode](https://github.com/ottogroup/SPQR/wiki/Standalone-Runtime-Mode)

## Duties & Responsibilities