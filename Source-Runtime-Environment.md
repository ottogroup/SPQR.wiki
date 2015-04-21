As outlined in the [environment introduction](https://github.com/ottogroup/SPQR/wiki/Runtime-Environments) the source runtime environment differs from the other ones. It does not listen to an internal message queue for incoming items it simply forwards to the assigned component but it establishes itself a connection with an external data source.

Therefore it does not provide a loop where it listens for incoming messages but executes the [source](https://github.com/ottogroup/SPQR/wiki/Source) component inside a dedicated thread passing on itself as callback for handling messages received from the attached external data sink. 

On an incoming message the attached source forwards the item to the callback 

```java
com.ottogroup.bi.spqr.pipeline.component.source.IncomingMessageCallback#onMessage(com.ottogroup.bi.spqr.pipeline.message.StreamingDataMessage)
```

which in turn simply inserts it into the assigned queue.

For more information, please see the [source code](https://github.com/ottogroup/SPQR/blob/master/spqr-micro-pipeline/src/main/java/com/ottogroup/bi/spqr/pipeline/component/source/SourceRuntimeEnvironment.java).