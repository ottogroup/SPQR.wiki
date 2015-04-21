When creating SPQR the focus was clearly set on its ease of use. Next to pipeline instantiation this was a special issue when designing and implementing new framework [components](https://github.com/ottogroup/SPQR/wiki/SPQR-component-annotation). Developers should be enabled to create new pipeline components as fast as possible without the need to write too much of glue code.

Therefore SPQR was provided _runtime environment_ for each component type abstracting away lots of functionality like message retrieval and sending or communicating with a surrounding [micro pipeline](https://github.com/ottogroup/SPQR/wiki/Micro-Pipeline).

According to the three different component types the framework knows there exists three different runtime environments:

* [source runtime environment](https://github.com/ottogroup/SPQR/wiki/Source-Runtime-Environment)
* operator runtime environment or [delayed](https://github.com/ottogroup/SPQR/wiki/Delayed-Response-Operator-Runtime-Environment) and [direct response](https://github.com/ottogroup/SPQR/wiki/Direct-Response-Operator-Runtime-Environment) operators
* [emitter runtime environment](https://github.com/ottogroup/SPQR/wiki/Emitter-Runtime-Environment)

When instantiating a new pipeline component - e.g a source reader or content aggregator (operator) - one of the above-named environments gets instantiated and receives the component instance for execution. The environment handles all queue communication, lifecycle activities and provides each incoming message to its assigned component (...where the [source environment](https://github.com/ottogroup/SPQR/wiki/Source-Runtime-Environment) is obviously a special one as it does not receive  messages from an internal queue).