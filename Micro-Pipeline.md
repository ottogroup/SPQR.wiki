To build a new micro pipeline the framework provides three different types of elements:

* [data source consumers](https://github.com/ottogroup/SPQR/wiki/Source) which received events and inject them into the pipeline and
* [data stream operators](https://github.com/ottogroup/SPQR/wiki/Operator) which process a data stream element wise
* [data stream emitters](https://github.com/ottogroup/SPQR/wiki/Emitter) that export a stream of data to an arbitrary sink

## Data Source Consumer
With respect to its name, an element of this type consumes data from a source and publishes it into the pipeline. It serves as an intermediary between an arbitrary source, eg. [Twitter](https://github.com/ottogroup/SPQR/tree/master/spqr-operators/spqr-twitter), RDBMS tables, or click stream providers, and the configured operator elements.

Every pipeline specification must start with a source configuration to receive any data. A pipeline must provide at least one source per specification. [Learn more](https://github.com/ottogroup/SPQR/wiki/Source) about sources and [how to build](https://github.com/ottogroup/SPQR/wiki/Build-your-own-SPQR-Source) them.

## Operator
As data source consumers are responsible for reading data from external sources, processor elements provide features to filter or modify transferred data, eg. filter by content or [aggregate](https://github.com/ottogroup/SPQR/tree/master/spqr-operators/spqr-json/src/main/java/com/ottogroup/bi/spqr/operator/json/aggregator). Every pipeline is allowed to have any number of operators, it may even have none at all. 

[Learn more](https://github.com/ottogroup/SPQR/wiki/Operator) about processors and [how to build](https://github.com/ottogroup/SPQR/wiki/Build-your-own-SPQR-Operator) them.

## Emitter 
The emitter component allows a pipeline to export its data to any sink type. Therefore it subscribes itself to either a source or an operator. As data may be intended for more than one sink a pipeline is allowed to have any number of emitters.

[Lean more](https://github.com/ottogroup/ASAP/wiki/Data-Stream-Emitter) about emitters and [how to build](https://github.com/ottogroup/ASAP/wiki/BYO-Data-Stream-Emitter) them.

# Asynchronism
To achieve the overall goal of asynchronism each micro pipeline ensures that all messages floating through its components are processed independently and (possibly) in parallel. Therefore micro pipelines maintain their own [executor service](http://docs.oracle.com/javase/7/docs/api/java/util/concurrent/ExecutorService.html).