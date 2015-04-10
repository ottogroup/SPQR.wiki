The SPQR framework relies on two different server node types: 
* [Processing Node](Processing Node)
* Resource Manager

The first one handles all computation jobs executed from within previously instantiated [micro pipelines](https://github.com/ottogroup/SPQR/wiki/Micro-Pipeline). The latter keeps track of all SPQR cluster nodes (processing nodes) and pipelines distributed among those nodes. 

This wiki page focuses on the resource manager and its internals. 

## Duties & Responsibilities