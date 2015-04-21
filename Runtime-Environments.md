When creating SPQR the focus was clearly set on its ease of use. Next to pipeline instantiation this was a special issue when designing and implementing new framework [components](https://github.com/ottogroup/SPQR/wiki/SPQR-component-annotation). Developers should be enabled to create new pipeline components as fast as possible without the need to write too much of glue code.

Therefore SPQR was provided _runtime environment_ for each component type abstracting away lots of functionality like message retrieval and sending or communicating with a surrounding [micro pipeline](https://github.com/ottogroup/SPQR/wiki/Micro-Pipeline).

* source runtime environment
* operator runtime environment
* emitter runtime environment

When instantiating a new pipeline component - e.g a source reader or content aggregator (operator) - one of the above-named environments gets instantiated and receives the component instance for execution. Incoming messages are provided to the component that lives inside a runtime's body.