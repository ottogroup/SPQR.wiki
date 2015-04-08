This tutorial will show you how to implement, annotated and deploy your own [delayed response operator component](https://github.com/ottogroup/SPQR/wiki/Delayed-Response-Operator). The snippets down below show how to write a simple content aggregator. You can find the [complete listing](https://github.com/ottogroup/SPQR/blob/master/spqr-operators/spqr-json/src/main/java/com/ottogroup/bi/spqr/operator/json/aggregator/JsonContentAggregator.java) in our repository.

The 

# The simple stuff
Like all component implementations you are requested to provide getter and setter methods for accessing the component identifier and its type. Additionally, each operator must provide a getter for reading the total number of processed messages.

# Lifecycle
Each component provides two lifecycle methods that are - according to their name - invoked on component _initialization_ and during its _shutdown_. 

## initialize(Properties)
The initialize method does .. what it's name says: it may be used to initialize the component instance. It receives all key/value pairs provided to the component configuration which lives inside a pipeline definition. 

In this case we retrieve the paths to aggregate content from:

```java
public void initialize(Properties properties) throws RequiredInputMissingException,
    ComponentInitializationFailedException {
		
  /////////////////////////////////////////////////////////////////////////////////////
  // assign and validate properties
  if(StringUtils.isBlank(this.id))
    throw new RequiredInputMissingException("Missing required component identifier");
		
  this.pipelineId = StringUtils.trim(properties.getProperty(CFG_PIPELINE_ID));		
  this.documentType = StringUtils.trim(properties.getProperty(CFG_DOCUMENT_TYPE));
  if(StringUtils.equalsIgnoreCase(properties.getProperty(CFG_FORWARD_RAW_DATA), "false"))
    this.storeForwardRawData = false;
	
  for(int i = 1; i < Integer.MAX_VALUE; i++) {
    String name = properties.getProperty(CFG_FIELD_PREFIX + i + ".name");
    if(StringUtils.isBlank(name))
      break;
    String path = properties.getProperty(CFG_FIELD_PREFIX + i + ".path");
    String valueType = properties.getProperty(CFG_FIELD_PREFIX + i + ".type");
    this.fields.add(new JsonContentAggregatorFieldSetting(
      name, path.split("\\."), 
      StringUtils.equalsIgnoreCase("STRING", valueType) ? 
           JsonContentType.STRING : JsonContentType.NUMERICAL));
  }
  /////////////////////////////////////////////////////////////////////////////////////
		
  if(logger.isDebugEnabled())
    logger.debug("json content aggregator [id="+id+"] initialized");
}
```


## shutdown
The shutdown method is invoked by the surrounding micro pipeline. Typically this happens when the micro pipeline itself is shut down. But in case the micro pipeline tries to handle error situations on its own it may shut down and restart selected components on its own.

When the shutdown method get triggered it must ensure that all consumed resources are freed and notified about the shutdown. 

In the case of our content aggregator there are no resources to free and thus the _shutdown_ method looks as follows

```java
public boolean shutdown() {
  return true;
}
```

# Message processing
The operator is invoked for each incoming message which it extracts all values from that are referenced inside the previously provided configuration. To extract values it provides two methods:

```java
protected String getTextFieldValue(final JsonNode jsonNode, final String[] fieldPath) {
  int fieldAccessStep = 0;
  JsonNode contentNode = jsonNode;
  while(fieldAccessStep < fieldPath.length) {
    contentNode = contentNode.get(fieldPath[fieldAccessStep]);
    fieldAccessStep++;
  }	
  return contentNode.textValue();
}

protected long getNumericalFieldValue(final JsonNode jsonNode, final String[] fieldPath) {
  int fieldAccessStep = 0;
  JsonNode contentNode = jsonNode;
  while(fieldAccessStep < fieldPath.length) {
    contentNode = contentNode.get(fieldPath[fieldAccessStep]);
    fieldAccessStep++;
  }	
  return contentNode.asLong();
}
```

Next to content extraction, the operator aggregates values for either a number of messages or a given timespan. To store values found so far, it holds a variable which serves as temporary storage:

```java
public class JsonContentAggregator implements DelayedResponseOperator {
   /** result document - reset after specified duration */
  private JsonContentAggregatorResult resultDocument = null;
  ...  
}
```