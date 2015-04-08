This tutorial will show you how to implement, annotated and deploy your own [direct response operator component](https://github.com/ottogroup/SPQR/wiki/Direct-Response-Operator). The snippets down below show how to write a simple content filter. You can find the [complete listing](https://github.com/ottogroup/SPQR/blob/master/spqr-operators/spqr-json/src/main/java/com/ottogroup/bi/spqr/operator/json/filter/JsonContentFilter.java) in our repository.

# The simple stuff
Like all component implementations you are requested to provide getter and setter methods for accessing the component identifier and its type. Additionally, each operator must provide a getter for reading the total number of processed messages.


# Lifecycle
Each component provides two lifecycle methods that are - according to their name - invoked on component _initialization_ and during its _shutdown_. 

## shutdown
The shutdown method is invoked by the surrounding micro pipeline. Typically this happens when the micro pipeline itself is shut down. But in case the micro pipeline tries to handle error situations on its own it may shut down and restart selected components on its own.

When the shutdown method get triggered it must ensure that all consumed resources are freed and notified about the shutdown. 

In the case of our content filter there are no resources to free and thus the _shutdown_ method looks as follows

```java
public boolean shutdown() {
		return true;
	}
```