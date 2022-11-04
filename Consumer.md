# Handler overview

Every handler must implement [KafkaConsumerHandler](https://github.com/Rades98/Raduz.KafkaClient/blob/main/Raduz.KafkaClient.Contracts/Consumer/Handler/KafkaConsumerHandler.cs) to be registered and used in [ConsumingService](https://github.com/Rades98/Raduz.KafkaClient/blob/main/Raduz.KafkaClient.Consumer/ConsumingService.cs). <br>Criteria to call specific handler from consuming service are: 
+ Topic name 
+ AVRO Schema
<br>In other way [NotImplementedHandlerException](https://github.com/Rades98/Raduz.KafkaClient/blob/main/Raduz.KafkaClient.Consumer/Exceptions/NotImplementedHandlerException.cs) will be thrown

## Configuration
There is need to set up kafka client in appsettings.json or there should be built configuration obtaining theese data.<br>

``` json
"KafkaClientConsumerConfig": {
    "GroupId": "{CONSUMER-GROUP-ID}",
    "BootstrapServers": "{YOUR-BOOTSTRAP-KAFKA-SERVER}",
    "AutoOffsetReset" : 1,
    //OPTIONAL f.e.
    "SecurityProtocol": 3,
    "SaslMechanism": {SASL-MECHANISM},
    "SaslUsername": "{SASL-USER-NAME}",
    "SaslPassword": "{SASL-USER-PASSWORD}"
  },
  "SchemaRegistryConfig": {
    "Url": "{SCHEMA-REGISTRY-URL}",
    //OPTIONAL f.e.
    "BasicAuthUserInfo": "{KEY}:{TOKEN}"
  }
```

### KafkaClientConsumerConfig 
+ inherits from [confluent doku](https://docs.confluent.io/platform/current/clients/confluent-kafka-dotnet/_site/api/Confluent.Kafka.ConsumerConfig.html) 
+ MaxConsumeRetryCount count of retries (retry pattern)

### SchemaRegistryConfig 
+ inherits from [confluent doku](https://docs.confluent.io/platform/current/clients/confluent-kafka-dotnet/_site/api/Confluent.SchemaRegistry.SchemaRegistryConfig.html)

Register [ConfigureKafkaConsumer](https://github.com/Rades98/Raduz.KafkaClient/blob/main/Raduz.KafkaClient.Consumer/DependencyRegistrations.cs)

## Usage

### Handler
Creating handler is realy easy, cause only thing that you need is just to create class implementing abstract class KafkaConsumerHandler and provide some generated object from your AVRO scheme and topic name. All Handlers are registered automagically, so you don't have to do any actions. Just create handler for topic and its avro object implementing ISpecificRecord.

``` cs
public class YourRequest : KafkaConsumerHandler<{YOUR-AVRO-OBJECT}>
{
   public YourRequest() : base("{TOPIC-NAME}")
   {
   }
  
   public override async Task HandleAsync({YOUR-AVRO-OBJECT} record, CancellationToken ct)
   {
      //await DO WORK f.e. store data to db or smth
   }
}
```  

Handler's base class contains PauseConsumption and ReturnConsumption methods, which can be used to pause consumption, if there is error with your database and while is database down, consumption is paused. When database will be up again, you just can easilly call ReturnConsumption. This mechanism is implemented in ConsumerManager, which can be injected to any other object.

### Pipelines
You can create Pipelines for logging, or exception handling for all handlers by implementing [IConsumerPipelineBehaviour](https://github.com/Rades98/Raduz.KafkaClient/blob/main/Raduz.KafkaClient.Contracts/Consumer/PipelineBehaviours/IConsumerPipelineBehaviour.cs). 
<br> for example like this:
``` cs
public class ExceptionHandlingPipeline : IConsumerPipelineBehaviour
{
   private readonly ILogger<ExceptionHandlingPipeline> _logger;

   public ExceptionHandlingPipeline(ILogger<ExceptionHandlingPipeline> logger)
   {
      _logger = logger ?? throw new ArgumentNullException(nameof(logger));
   }

   public async Task Handle(HandlerDelegate next, ISpecificRecord data, string topicName, CancellationToken ct)
   {
      _logger.LogInformation("Handling data of topic: {topic}", topicName);

      try
      {
         await next();
      }
      catch(Exception e)
      {
	 _logger.LogError("Error occured while handling topic: {error}", e);
      }
   }
}
``` 

### Exception handling
For handling consumer exceptions (not handler's exceptions like db disconnection) you can use [IConsumerExceptionHandler](https://github.com/Rades98/Raduz.KafkaClient/blob/main/Raduz.KafkaClient.Contracts/Consumer/IConsumerExceptionHandler.cs), if there is no object implementing this interface created, consumer may end its consumption due to the some thrown and not handled error. 

<br> This is place, where you can publish, or log somehow death letters of unconsumable data in topics for example.
``` cs
internal class ExceptionHandler : IConsumerExceptionHandler
{
   public Task Handle(Exception? e)
   {
      //Some log of errors
      return Task.CompletedTask;
   }
}
```

### ConsumerManager
Inject IConsumerManager to pause/return consumer consumption. While is paused, offset will be of the same value, as it was. No reading is performed from Kafka with consuming service.<br>
This object can be injected to pipeline as well.

