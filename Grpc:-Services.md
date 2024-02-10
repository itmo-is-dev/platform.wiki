# General

Use `AddPlatformGrpcServices` extension method on `IServiceCollection` to configure gRPC services located on your server. This extension will register grpc and grpc server reflection in DI. 

```cs
collection.AddPlatformGrpcServices();
```

## Samples
- https://github.com/itmo-is-dev/platform/tree/master/samples/Itmo.Dev.Platform.Grpc.Samples/Services

# Interceptors

You can configure interceptors for your services by passing a delegate to `AddPlatformGrpcServices` and calling `AddInterceptor` on provided builder.

```cs
collection.AddPlatformGrpcServices(services => services
    .AddInterceptor<SampleServiceInterceptor>());
```

# Header handlers

You can register a handler that process header on each incoming request via implementing `IPlatformGrpcHeaderHandler` interface and calling `AddHeaderHandler` on builder provided by `AddPlatformGrpcServices`.

```cs
collection.AddPlatformGrpcServices(services => services
    .AddHeaderHandler<HeaderHandler>());
```