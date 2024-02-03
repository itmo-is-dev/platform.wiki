# Direct consumers

To handle consumer messages, you have to implement `IKafkaConsumer<,>` interface. First generic parameter denotes a message key type, while second – message value type.

This interface requires you to implement a singe `HandleAsync` method.

```cs
public ValueTask HandleAsync(
    IEnumerable<IKafkaConsumerMessage<MessageKey, MessageValue>> messages,
    CancellationToken cancellationToken)
```

After that, you need to register your consumer handler, see [consumer configuration Wiki](https://github.com/itmo-is-dev/platform/wiki/Kafka:-Configuration#consumer) for registration documentation and samples.

## Samples
- https://github.com/itmo-is-dev/platform/tree/master/samples/Itmo.Dev.Platform.Kafka.Samples/Consumer

# Inbox consumers

To use inbox pattern for consumer message handling, you have to implement `IKafkaInboxHandler<,>` interface, it's generic parameters correspond to `IKafkaConsumerHandler<,>` generic parameters.

This interface requires you to implement a singe `HandleAsync` method.

```cs
public ValueTask HandleAsync(
    IEnumerable<IKafkaInboxMessage<MessageKey, MessageValue>> messages,
    CancellationToken cancellationToken)
```

`IKafkaInboxMessage<,>` interface allows for granular control over inbox message handling result. You can use its `SetResult(MessageHandleResult)` method for specifying this result. 

`MessageHandleResult` enum has a number of values:
- `Success`
Marks message as successfully handled. It will no longer be handled by your application.
- `Failure`
Marks message as failed to handle. It will no longer be handled by your application.
- `Ignored`
Marks message as not handled. It will be handled by your application at the next inbox execution until it receives `Success` or `Failure` result.

Default result, used when `SetResult` method was not called on instance of `IKafkaInboxMessage<,>`, is configurable.

After implementing inbox handler you have to register it, see [inbox confiuration Wiki](https://github.com/itmo-is-dev/platform/wiki/Kafka:-Configuration#inbox) for registration and configuration documentation, as well the samples.

## Samples
- https://github.com/itmo-is-dev/platform/tree/master/samples/Itmo.Dev.Platform.Kafka.Samples/ConsumerInbox