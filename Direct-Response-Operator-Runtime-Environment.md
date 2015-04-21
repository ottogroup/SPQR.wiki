This environment provides a runtime for [direct response operators](https://github.com/ottogroup/SPQR/wiki/Direct-Response-Operator). It listens to the attached queue for incoming messages where each new item is handed over to the assigned operator for further processing.

Compared to the [emitter runtime environment](https://github.com/ottogroup/SPQR/wiki/Emitter-Runtime-Environment) or the [delayed response operator runtime environment](https://github.com/ottogroup/SPQR/wiki/Delayed-Response-Operator-Runtime-Environment) this environment awaits a response from the operator. The retrieved messages (0..n) get inserted into the attached output queue.

As waiting for new messages is required the environment is implemented as _java.lang.Runnable_ and keeps on spinning until it is interrupted by the surrounding [micro pipeline](https://github.com/ottogroup/SPQR/wiki/Micro-Pipeline).

For more information, please see the [source code](https://github.com/ottogroup/SPQR/blob/master/spqr-micro-pipeline/src/main/java/com/ottogroup/bi/spqr/pipeline/component/operator/DirectResponseOperatorRuntimeEnvironment.java).