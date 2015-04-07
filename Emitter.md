Emitter components establish connections with data sinks which receive results of a [micro pipelines](https://github.com/ottogroup/SPQR/wiki/Micro-Pipeline). 

Each implementation of this type must follow the [emitter interface](https://github.com/ottogroup/SPQR/blob/master/spqr-base/src/main/java/com/ottogroup/bi/spqr/pipeline/component/emitter/Emitter.java). Next to methods which are required by all components, an emitter must provide a method for processing incoming messages and a getter for fetching the total number of messages processed so far.

### Tutorial
To learn more on how to implement your own SPQR emitter component, follow this [tutorial](https://github.com/ottogroup/SPQR/wiki/Build-your-own-SPQR-Emitter).