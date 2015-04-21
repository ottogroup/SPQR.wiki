When creating SPQR, we tried to ease the use of it as much as possible, especially when it comes to the implementation of new [components](https://github.com/ottogroup/SPQR/wiki/SPQR-component-annotation). The clear focus for developers extending the framework should lie on how to process incoming messages instead of writing glue code.

Therefore SPQR provides a _runtime environment_ for each component type known to the framework: 

* source runtime environment
* operator runtime environment
* emitter runtime environment

When instantiating a new pipeline component - e.g a source reader or content aggregator (operator) - one of the above-named environments gets instantiated and receives the component instance for execution. Incoming messages are provided to the component that lives inside a runtime's body.