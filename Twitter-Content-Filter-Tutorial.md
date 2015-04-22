This tutorial shows how to set up a pipeline which reads content from a source, filters it for specific values and copies the results into a destination (here: kafka topic). 

To learn more about the configuration format, please read the [associated documentation](https://github.com/ottogroup/SPQR/wiki/Micro-Pipeline-Configuration) on that topic.

We assume that you have a standalone processing node up and running. If not, see the [build and deployment instruction](https://github.com/ottogroup/SPQR/wiki/Build%20and%20Deployment%20instructions) for guidance.

## General settings
The pipeline set up in this use case is named twitter-filter-to-kafka_.

## Queues
As this pipelines reads content from a source, forwards it to a filter and finally writes it to a sink, we need two queues for exchanging data between pipeline components:

* twitter-content (raw data received from twitter streaming api)
* filtered-content (filtered content)

## Components
The pipeline configures three components:

* [source](https://github.com/ottogroup/SPQR/wiki/Source)
* [direct response operator](https://github.com/ottogroup/SPQR/wiki/Direct-Response-Operator)
* [emitter](https://github.com/ottogroup/SPQR/wiki/Emitter)

The source component establishes a connection with the [Twitter](https://dev.twitter.com/streaming/overview) streaming api using the [spqr-twitter](https://github.com/ottogroup/SPQR/tree/master/spqr-operators/spqr-twitter) source. 

All incoming data is handed over to the direct response operator which filters the contents for a specific value in _data.cs-host_ using the filter operator found in [spqr-json](https://github.com/ottogroup/SPQR/tree/master/spqr-operators/spqr-json).

The matching events are finally written to [Kafka](http://kafka.apache.org) using the emitter found in [spqr-kafka](https://github.com/ottogroup/SPQR/tree/master/spqr-operators/spqr-kafka).

## Deployment
To put the pipeline to life, we assume that you have a Kafka instance available somewhere and that a [processing node](https://github.com/ottogroup/SPQR/wiki/Processing-Node) is running in [standalone mode](https://github.com/ottogroup/SPQR/wiki/Standalone-Runtime-Mode) (to keep things simple). 

As the processing node comes with a set of pre-installed components, all you have to do, is POST the configuration shown below to processing node running at port 7070 (localhost): (configuration is assumed to live inside file [twitter-filter-to-kafka.json](https://github.com/ottogroup/SPQR/blob/master/spqr-node/src/test/resources/twitter-filter-to-kafka.json))

```
curl -H "Content-Type: application/json" -X POST -d @twitter-filter-to-kafka.json http://localhost:7070/pipelines/
```

The response should look like the following and the Kafka topic should receive incoming data:

```
{
  state: "OK"
  msg: ""
  pid: "twitter-filter-to-kafka"
}
```

## Configuration
```json
{
  "id" : "twitter-filter-to-kafka",
  "queues" : [ 
    { "id" : "twitter-content", "queueSettings" : null },
    { "id" : "filtered-content", "queueSettings" : null } 
  ],
  "components" : [ {
    "id" : "twitter-stream-reader",
    "type" : "SOURCE",
    "name" : "twitterSource",
    "version" : "0.0.1",
    "settings" : {
      "twitter.consumer.key" : "<your_consumer_key>",
      "twitter.consumer.secret" : "<your_consumer_secret>",
      "twitter.token.key" : "<your_token_key>",
      "twitter.token.secret" : "<your_token_secret>",
      "twitter.tweet.terms" : "fifa,uefa,soccer"
    },
    "fromQueue" : "",
    "toQueue" : "twitter-content"
  },  
  {
    "id" : "twitter-content-filter",
    "type" : "DIRECT_RESPONSE_OPERATOR",
    "name" : "jsonContentFilter",
    "version" : "0.0.1",
    "settings" : {
      "field.1.path": "text",
      "field.1.expression": "(?i).*soccer.*",
      "field.1.type": "STRING"
    },
    "fromQueue": "twitter-content",
    "toQueue": "filtered-content"
  }, 
  {
    "id" : "kafka-topic-emitter",
    "type" : "EMITTER",
    "name" : "kafkaEmitter",
    "version" : "0.0.1",
    "settings" : {
      "clientId" : "twitterToKafka",
      "topic" : "twitter",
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