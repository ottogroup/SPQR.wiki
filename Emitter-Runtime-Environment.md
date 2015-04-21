The runtime environment to execute [emitter components](https://github.com/ottogroup/SPQR/wiki/Emitter) simply listens to the attached message queue for new items. Each incoming message is handed over to the assigned emitter for further processing.

As _waiting for new messages_ is required the environment is implemented as _java.lang.Runnable_ and keeps on spinning until it is interrupted by the surrounding [micro pipeline](https://github.com/ottogroup/SPQR/wiki/Micro-Pipeline). 

For more information, please see the [source code](https://github.com/ottogroup/SPQR/blob/master/spqr-micro-pipeline/src/main/java/com/ottogroup/bi/spqr/pipeline/component/emitter/EmitterRuntimeEnvironment.java).