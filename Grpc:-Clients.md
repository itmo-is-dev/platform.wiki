# General

Use `AddPlatformGrpcClients` extensions method on `IServiceCollection` to configure gRPC clients in your application. It accepts a delegate that allows you to configure builder for client configurations.

## Samples
- https://github.com/itmo-is-dev/platform/blob/master/samples/Itmo.Dev.Platform.Grpc.Samples/Clients/Extensions.cs

# Services

Platform library binds clients to services. This allows you to specify configuration for specific service just once, and clients for multiple gRPC services located on it.

You can use `AddService` method on builder provided by `AddPlatformGrpcClients`. You must specify service name, and provide its configuration. 

```cs
.AddService(service => service
    .Called("sample")
    .WithConfiguration(configuration.GetSection("Sample:Grpc"))
```

## Configuration schema

```json
{
  "Address": string
}
```

- Address\
An url to service you want to configure

## Configuration example

```json
{
  "Sample": {
    "Grpc": {
      "Address": "localhost:8080"
    }
  }
}
```