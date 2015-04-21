This environment provides a runtime for [delayed response operators](https://github.com/ottogroup/SPQR/wiki/Delayed-Response-Operator). It listens to the attached queue for incoming messages where each new item is handed over to the assigned operator for further processing.

Compared to the [direct response operator runtime environment](https://github.com/ottogroup/SPQR/wiki/Direct-Response-Operator-Runtime-Environment) this environment does not await any response from the operator. Instead it hands over the message to the operator and notifies the assigned [delayed response operators wait strategy](https://github.com/ottogroup/SPQR/wiki/Delayed-Response-Operator-Wait-Strategy) about the new input. The strategy decides whether the results of the operator must be retrieved and inserted into the output queue or not. If the strategy decides so, it executes the callback method implemented by the environment:

```java
void DelayedResponseCollector#retrieveMessages()
```

The environment in turn fetches all results from the operator and inserts the items into the outgoing queue.

As waiting for new messages is required the environment is implemented as _java.lang.Runnable_ and keeps on spinning until it is interrupted by the surrounding [micro pipeline](https://github.com/ottogroup/SPQR/wiki/Micro-Pipeline).

For more information, please see the [source code](https://github.com/ottogroup/SPQR/blob/master/spqr-micro-pipeline/src/main/java/com/ottogroup/bi/spqr/pipeline/component/operator/DelayedResponseOperatorRuntimeEnvironment.java).