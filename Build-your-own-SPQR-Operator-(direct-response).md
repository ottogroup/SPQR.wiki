This tutorial will show you how to implement, annotated and deploy your own [direct response operator component](https://github.com/ottogroup/SPQR/wiki/Direct-Response-Operator). The snippets down below show how to write a simple content filter. You can find the [complete listing](https://github.com/ottogroup/SPQR/blob/master/spqr-operators/spqr-json/src/main/java/com/ottogroup/bi/spqr/operator/json/filter/JsonContentFilter.java) in our repository.

# The simple stuff
Like all component implementations you are requested to provide getter and setter methods for accessing the component identifier and its type. Additionally, each operator must provide a getter for reading the total number of processed messages.

# Lifecycle
Each component provides two lifecycle methods that are - according to their name - invoked on component _initialization_ and during its _shutdown_. 

## initialize(Properties)
The initialize method does .. what it's name says: it may be used to initialize the component instance. It receives all key/value pairs provided to the component configuration which lives inside a pipeline definition. 

In this case we retrieve the paths and expressions to apply on the message content:

```java
public void initialize(Properties properties) throws RequiredInputMissingException, 
     ComponentInitializationFailedException {
		
  for(int i = 1; i < Integer.MAX_VALUE; i++) {
    String expression = properties.getProperty(CFG_FIELD_PREFIX + i + ".expression");
    if(StringUtils.isBlank(expression))
      break;
			
    String path = properties.getProperty(CFG_FIELD_PREFIX + i + ".path");
    String valueType = properties.getProperty(CFG_FIELD_PREFIX + i + ".type");
			
    this.fields.add(new JsonContentFilterFieldSetting(
        path.split("\\."), expression, 
        StringUtils.equalsIgnoreCase("STRING", valueType) ? 
            JsonContentType.STRING : JsonContentType.NUMERICAL));
  }
		
  if(logger.isDebugEnabled())
    logger.debug("json content filter [id="+id+"] initialized");		
}
```


## shutdown
The shutdown method is invoked by the surrounding micro pipeline. Typically this happens when the micro pipeline itself is shut down. But in case the micro pipeline tries to handle error situations on its own it may shut down and restart selected components on its own.

When the shutdown method get triggered it must ensure that all consumed resources are freed and notified about the shutdown. 

In the case of our content filter there are no resources to free and thus the _shutdown_ method looks as follows

```java
public boolean shutdown() {
  return true;
}
```

# Content evaluation
## Content retrieval
In order to evaluate content against a pre-assigned expression, the content must be extracted from the JSON object representation. The following methods will do the job:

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
```

```java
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