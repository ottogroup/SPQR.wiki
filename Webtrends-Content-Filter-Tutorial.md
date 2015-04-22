This tutorial shows how to set up a pipeline which reads content from a source, filters it for specific values and copies the results into a destination (here: kafka topic). 

To learn more about the configuration format, please read the [associated documentation](https://github.com/ottogroup/SPQR/wiki/Micro-Pipeline-Configuration) on that topic.

We assume that you have a standalone processing node up and running. If not, see the [build and deployment instruction](https://github.com/ottogroup/SPQR/wiki/Build%20and%20Deployment%20instructions) for guidance.

## General settings
The pipeline set up in this use case is named _webtrends-filter-to-kafka_.

## Queues
As this pipelines reads content from a source, forwards it to a filter and finally writes it to a sink, we need two queues for exchanging data between pipeline components:

* webtrends-content (raw data received from webtrends streaming api)
* filtered-content (filtered content)

## Components
The pipeline configures three components:

* [source](https://github.com/ottogroup/SPQR/wiki/Source)
* [direct response operator](https://github.com/ottogroup/SPQR/wiki/Direct-Response-Operator)
* [emitter](https://github.com/ottogroup/SPQR/wiki/Emitter)

The source component establishes a connection with the [Webtrends](https://www.webtrends.com) streaming api using the [spqr-webtrends](https://github.com/ottogroup/SPQR/tree/master/spqr-operators/spqr-webtrends) source. 

All incoming data is handed over to the direct response operator which filters the contents for a specific value in _data.cs-host_ using the filter operator found in [spqr-json](https://github.com/ottogroup/SPQR/tree/master/spqr-operators/spqr-json).

The matching events are finally written to [Kafka](http://kafka.apache.org) using the emitter found in [spqr-kafka](https://github.com/ottogroup/SPQR/tree/master/spqr-operators/spqr-kafka).

## Deployment
To put the pipeline to life, we assume that you have a Kafka instance available somewhere and that a [processing node](https://github.com/ottogroup/SPQR/wiki/Processing-Node) is running in [standalone mode](https://github.com/ottogroup/SPQR/wiki/Standalone-Runtime-Mode) (to keep things simple). 

As the processing node comes with a set of pre-installed components, all you have to do, is POST the configuration shown below to processing node running at port 7070 (localhost): (configuration is assumed to live inside file [webtrends-filter-to-kafka.json](https://github.com/ottogroup/SPQR/blob/master/spqr-node/src/test/resources/webtrends-filter-to-kafka.json))

```
curl -H "Content-Type: application/json" -X POST -d @webtrends-filter-to-kafka.json http://localhost:7070/pipelines/
```

The response should look like the following and the Kafka topic should receive incoming data:

```
{
  state: "OK"
  msg: ""
  pid: "webtrends-filter-to-kafka"
}
```

## Configuration
```json
{
  "id" : "webtrends-filter-to-kafka",
  "queues" : [ 
    { "id" : "webtrends-content", "queueSettings" : null },
    { "id" : "filtered-content", "queueSettings" : null } 
  ],
  "components" : [ {
    "id" : "webtrends-stream-reader",
    "type" : "SOURCE",
    "name" : "webtrendsSource",
    "version" : "0.0.1",
    "settings" : {
      "webtrends.stream.version" : "2.1",
      "webtrends.auth.audience" : "auth.webtrends.com",
      "webtrends.stream.type" : "return_all",
      "webtrends.schema.version" : "2.1",
      "webtrends.auth.scope" : "sapi.webtrends.com",
      "webtrends.stream.url" : "ws://sapi.webtrends.com/streaming",
      "webtrends.auth.url" : "https://sauth.webtrends.com/v1/token",
      "webtrends.client.id" : "<your_client_id>",
      "webtrends.client.secret" : "<your_client_secret>",
      "webtrends.stream.query" : "select data.*"
    },
    "fromQueue" : "",
    "toQueue" : "webtrends-content"
  }, 
  
  {
    "id" : "webtrends-content-filter",
    "type" : "DIRECT_RESPONSE_OPERATOR",
    "name" : "jsonContentFilter",
    "version" : "0.0.1",
    "settings" : {
      "field.1.path": "data.cs-host",
      "field.1.expression": "www.my-site.com",
      "field.1.type": "STRING"
    },
    "fromQueue": "webtrends-content",
    "toQueue": "filtered-content"
  },
  
  {
    "id" : "kafka-topic-emitter",
    "type" : "EMITTER",
    "name" : "kafkaEmitter",
    "version" : "0.0.1",
    "settings" : {
      "clientId" : "webtrendsToKafka",
      "topic" : "webtrends",
      "metadataBrokerList" : "localhost:9092",
      "zookeeperConnect" : "localhost:2181",
      "messageAcking" : "false",
      "charset" : "UTF-8"
    },
    "fromQueue" : "filtered-content",
    "toQueue" : ""
  } ]
}
```