All components ([source](https://github.com/ottogroup/SPQR/wiki/Source), [operator](https://github.com/ottogroup/SPQR/wiki/Operator) and [emitter](https://github.com/ottogroup/SPQR/wiki/Emitter)) must be annotated with [SPQRComponent](https://github.com/ottogroup/SPQR/blob/master/spqr-base/src/main/java/com/ottogroup/bi/spqr/pipeline/component/annotation/SPQRComponent.java). This is required by the [repository](https://github.com/ottogroup/SPQR/wiki/SPQR-Component-Repository) to find all component implementations during startup or deployment. 

The annotation itself has four attributes to define the component:

* type: [SOURCE, DIRECT_RESPONSE_OPERATOR, DELAYED_RESPONSE_OPERATOR, EMITTER](https://github.com/ottogroup/SPQR/blob/master/spqr-base/src/main/java/com/ottogroup/bi/spqr/pipeline/component/MicroPipelineComponentType.java)
* name: unique identifier used from within [pipeline](https://github.com/ottogroup/SPQR/wiki/Micro-Pipeline) configuration to reference specific components
* version: version of the component implementation
* description: component description