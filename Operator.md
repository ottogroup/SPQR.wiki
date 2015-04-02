The _operator_ is one of the key building blocks of a [micro pipeline](https://github.com/ottogroup/SPQR/wiki/Micro-Pipeline). Compared to [sources](https://github.com/ottogroup/SPQR/wiki/Source) and [emitters](https://github.com/ottogroup/SPQR/wiki/Emitter) it is used to execute any _operation_ on [messages](https://github.com/ottogroup/SPQR/wiki/Streaming-Data-Message) floating through its body.

To support more than just _single message in, single message out_ operations, there exist two different specifications:

* [direct response operators](https://github.com/ottogroup/SPQR/wiki/Direct-Response-Operator)
* [delayed response operators](https://github.com/ottogroup/SPQR/wiki/Delayed-Response-Operator)

Direct response operators receive a single message, process its contents and return a response which may hold zero to _n_ results. 

Delayed response operators receive a single message and return immediately to the caller without any response. To retrieve their computation results a [wait strategy](https://github.com/ottogroup/SPQR/wiki/Delayed-Response-Operator-Wait-Strategy) must be provided which decides when to collect the data. Wait strategies may be content or timer based.

### Technical interface
Although a [technical interface](https://github.com/ottogroup/SPQR/blob/master/spqr-base/src/main/java/com/ottogroup/bi/spqr/pipeline/component/operator/Operator.java) for an operator exists, it must be specified during implementation time wether to provide a [delayed response](https://github.com/ottogroup/SPQR/blob/master/spqr-base/src/main/java/com/ottogroup/bi/spqr/pipeline/component/operator/DelayedResponseOperator.java) or a [direct response](https://github.com/ottogroup/SPQR/blob/master/spqr-base/src/main/java/com/ottogroup/bi/spqr/pipeline/component/operator/DirectResponseOperator.java) operator.

Both extend the common operator interface which does not suffice to create an operator at all. Thus implementations based on the common interface and annotated as being either a delayed or a direct response operator will fail to work in pipeline setups due to missing methods defined by the two distinct interfaces.

### Tutorial
To learn more about how to develop your own operator, please follow this [tutorial overview](https://github.com/ottogroup/SPQR/wiki/Build-your-own-SPQR-Operator) and select a specific type (direct or delayed response) to implement.