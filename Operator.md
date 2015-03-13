The _operator_ is one of the key building blocks of a [micro pipeline](https://github.com/ottogroup/SPQR/wiki/Micro-Pipeline). Compared to [sources](https://github.com/ottogroup/SPQR/wiki/Source) and [emitters](https://github.com/ottogroup/SPQR/wiki/Emitter) it is used to execute any _operation_ on [messages](https://github.com/ottogroup/SPQR/wiki/Streaming-Data-Message) floating through its body.

To support more than just _single message in, single message out_ operations, there exist two different specifications:

* [direct response operators](https://github.com/ottogroup/SPQR/wiki/Direct-Response-Operator)
* [delayed response operators](https://github.com/ottogroup/SPQR/wiki/Delayed-Response-Operator-Wait-Strategy)

Direct response operators receive a single message, process its contents and return a response which may hold zero to _n_ results. 

Delayed response operators receive a single message and return immediately to the caller without any response. To retrieve their computation results a [wait strategy](https://github.com/ottogroup/SPQR/wiki/Delayed-Response-Operator-Wait-Strategy) must be provided which decides when to collect the data. Wait strategies may be content or timer based.