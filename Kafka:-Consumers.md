To handle consumer messages, you have to implement `IKafkaConsumer<,>` interface. First generic parameter denotes a message key type, while second – message value type.

This interface requires you to implement a singe `HandleAsync` method.

```cs
public ValueTask HandleAsync(
    IEnumerable<IKafkaConsumerMessage<MessageKey, MessageValue>> messages,
    CancellationToken cancellationToken)
```


After that, you need to register your consumer handler, view [configuration Wiki](https://github.com/itmo-is-dev/platform/wiki/Kafka:-Configuration#consumer) for registration documentation and samples.