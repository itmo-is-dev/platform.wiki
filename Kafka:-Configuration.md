# General

To add platform Kafka to DI container, you should call `AddPlatformKafka` extension method on an `IServiceCollection` instance. This method accepts a delegate, that have to perform some configuration actions on a builder. This builder allows you to specify configuration, add consumers and producers.

```cs
collection.AddPlatformKafka(builder => builder
    .ConfigureOptions(configuration.GetSection("Presentation:Kafka")))
```

## Schema

```json
{
  "Host": string,
  "SecurityProtocol": string enum,
  "SslCaPem": string,
  "SaslMechanism": string enum,
  "SaslUsername": string,
  "SaslPassword": string
}
```

- Host
Bootstrap servers of Kafka cluster.
- SecurityProtocol
Enum that specifies a security protocol used for connection to Kafka cluster. Allowed values: `Plaintext` (default), `Ssl`, `SaslPlaintext`, `SaslSsl`). This value determines whether some other configuration values are required or not.
- SslCaPem
String representation of CA certificate. Required if SecurityProtocol is set to `Ssl` or `SaslSsl`.
- SaslMechanism
Enum that specifies Sasl mechanism used for connection to Kafka cluster. Allowed values: `Gssapi`, `Plain`, `ScramSha256`, `ScramSha512`, `OAuthBearer`. Used if SecurityProtocol is set to `SaslPlaintext` or `SaslSsl`, but not required (default value = `null`).
- SaslUsername
Username used to authorise when connecting to Kafka cluster. Required if SecurityProtocol is set to `SaslPlaintext` or `SaslSsl`.
- SaslPassword
Password used to authorise when connecting to Kafka cluster. Required if SecurityProtocol is set to `SaslPlaintext` or `SaslSsl`.

## Example configuration

```json
{
  "Presentation": {
    "Kafka": {
      "Host": "localhost:8001",
      "SecurityProtocol": "SaslSsl",
      "SslCaPem": "...",
      "SaslMechanism": "ScramSha512",
      "SaslUsername": "username",
      "SaslPassword": "password"
    }
  }
}
```

# Consumer

# Inbox

# Producer

# Outbox