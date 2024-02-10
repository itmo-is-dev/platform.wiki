## Table of contents 
- [Grpc](#grpc)
- [Kafka](#kafka)
- [BackgroundTasks](#backgroundtasks)

# Grpc

Wrapper library for easier gRPC client and services configuration.

## Usage documentation

- [Clients](https://github.com/itmo-is-dev/platform/wiki/Grpc:-Clients)
- [Services](https://github.com/itmo-is-dev/platform/wiki/Grpc:-Services)

# Kafka

A wrapper library for Confluent.Kafka, that provides common abstractions for implementing consumers, producers, inbox and outbox with Apache Kafka.

It uses Confluent.Kafka for Kafka integration and Itmo.Dev.Platform.MessagePersistence for inbox and outbox implementation.

## Usage documentation

- [Consumers](https://github.com/itmo-is-dev/platform/wiki/Kafka:-Consumers)
  - [Direct consumers](https://github.com/itmo-is-dev/platform/wiki/Kafka:-Consumers#direct-consumers)
  - [Inbox consumers](https://github.com/itmo-is-dev/platform/wiki/Kafka:-Consumers#inbox-consumers)
- [Producers](https://github.com/itmo-is-dev/platform/wiki/Kafka:-Producers)
- [Configuration](https://github.com/itmo-is-dev/platform/wiki/Kafka:-Configuration)

# BackgroundTasks

Configurable library for running application specific background tasks.
Supports task suspension, execution context persistence.

It uses Hangfire for scheduling and Postgres for storing library data.

## Usage documentation

- [Creating your own task](https://github.com/itmo-is-dev/platform/wiki/BackgroundTasks:-Creating-your-own-task)
- [Start your background task](https://github.com/itmo-is-dev/platform/wiki/BackgroundTasks:-Start-you-background-task)
- [Background task suspension](https://github.com/itmo-is-dev/platform/wiki/BackgroundTasks:-Background-task-suspension)
- [Configuration](https://github.com/itmo-is-dev/platform/wiki/BackgroundTasks:-Configuration)

## Patterns
- [Decomposition using State pattern](https://github.com/itmo-is-dev/platform/wiki/BackgroundTasks:-State-pattern)