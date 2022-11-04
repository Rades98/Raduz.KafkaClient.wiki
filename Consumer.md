# Handler overview

Every handler must implement [KafkaConsumerHandler](https://github.com/Rades98/Raduz.KafkaClient/blob/main/Raduz.KafkaClient.Contracts/Consumer/Handler/KafkaConsumerHandler.cs) to be registered and used in [ConsumingService](https://github.com/Rades98/Raduz.KafkaClient/blob/main/Raduz.KafkaClient.Consumer/ConsumingService.cs). <br>Criteria to call specific handler from consuming service are: 
+ Topic name 
+ AVRO Schema
<br>In other way TODO !KafkaConsumerNotImplementedException! will be thrown

## Configuration
There is need to set up kafka client in appsettings.json or there should be built configuration obtaining theese data.<br>
### KafkaClientConsumerConfig 
+ inherits from [confluent doku](https://docs.confluent.io/platform/current/clients/confluent-kafka-dotnet/_site/api/Confluent.Kafka.ConsumerConfig.html) 
+ MaxConsumeRetryCount count of retries (retry pattern)

### SchemaRegistryConfig 
+ inherits from [confluent doku](https://docs.confluent.io/platform/current/clients/confluent-kafka-dotnet/_site/api/Confluent.SchemaRegistry.SchemaRegistryConfig.html)

Register [ConfigureKafkaConsumer](https://github.com/Rades98/Raduz.KafkaClient/blob/main/Raduz.KafkaClient.Consumer/DependencyRegistrations.cs)

## Usage
``` cs
  var = "TODO";
``` 

## Pipelines
You can create Pipelines for logging, or exception handling for all handlers by implementing [IConsumerPipelineBehaviour](https://github.com/Rades98/Raduz.KafkaClient/blob/main/Raduz.KafkaClient.Contracts/Consumer/PipelineBehaviours/IConsumerPipelineBehaviour.cs). 

### Usage
``` cs
  var = "TODO";
``` 

## Exception handling
For handling consumer exceptions (not handler's exceptions like db disconnection) you can use [IConsumerExceptionHandler](https://github.com/Rades98/Raduz.KafkaClient/blob/main/Raduz.KafkaClient.Contracts/Consumer/IConsumerExceptionHandler.cs), if there is no object implementing this interface created, consumer may end its consumption due the throw of error. 

### Usage
``` cs
  var = "TODO";
```
