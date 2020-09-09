Welcome to the lagom-pb wiki!

_**Scala**_ Developer velocity in [Lagom](https://www.lagomframework.com/documentation/1.6.x/scala/Home.html) with Google Protocol Buffers.

* [Overview](#overview)

* [Get Started](#get-started)

* [Write Model Implementation](#write-model-implementation)

* [Read Model Implementation](#read-model-implementation)

* [Rest API Implementation](#rest-api-implementation)

* [gRPC Implementation](#grpc-implementation)

* [Configuration](#configuration)

* [Deployment](#deployment)

* [Instrumentation](#instrumentation)


## Overview

[Lagom](https://www.lagomframework.com/documentation/1.6.x/scala/Home.html) is a battle-tested framework, offering great development environment out of the box, easy deployment configuration and great documentation about Event Sourcing and CQRS which is not trivial for the average engineer.

So [lagom-pb](https://github.com/super-flat/lagom-pb) adds to [Lagom](https://www.lagomframework.com/documentation/1.6.x/scala/Home.html) a set of tools that can make the development of both REST and gRPC micro-services even easier by:

1. Hiding all the distractions of [Akka](https://doc.akka.io/docs/akka/current/typed/persistence.html#event-sourcing) concepts when necessary

1. Allowing simple and by the book events and commands handler

1. Using [Google Protocol Buffers](https://developers.google.com/protocol-buffers) for the definitions of commands, events and state and making use of the same for REST API requests and response

1. Offering out of the box simple instrumentation using [Kamon](https://github.com/kamon-io/Kamon)

### What do we mean by Simple events and commands handlers?

* Commands handlers : given current state of an entity and some command, validate the command and return an event (or fail). So we can depict a command handler as follow: `(Command, State) => Event`.

* Events handlers: given current state of an entity and an event, return a new state for that entity (never fail!). So we can depict an event handler as follow: `(Event, State) => State`.

As much as these concepts are sweetly handled in [Lagom](https://www.lagomframework.com/documentation/1.6.x/scala/Home.html) they do not make it flexible for a developer to focus solely on the business logic because he has to deal with some Akka concepts.

So we believe given the developer simple interfaces with very limited Akka concepts can enhance velocity in implementation and in testing by merely focusing on what is at stake which is the business model. Of course some [Google Protocol Buffers](https://developers.google.com/protocol-buffers) knowledge are needed.

We will see in the upcoming sections how one can easily implement an events and commands handlers.

## Get Started

There are only two libraries that are required:

* [lagompb-core](https://search.maven.org/search?q=a:lagompb-core_2.13) which comes bundled with:

   * akka-grpc runtime
   
   * scalapb runtime

   * play-grpc runtime

* [lagompb-plugin](https://search.maven.org/search?q=a:lagompb-plugin) which comes bundled with:

   * [scalapb protoc plugin](https://github.com/scalapb/ScalaPB)

   * [akka-grpc sbt plugin](https://github.com/akka/akka-grpc/tree/master/sbt-plugin/src)

   * [lagom sbt plugin](https://github.com/lagom/lagom/tree/master/dev/sbt-plugin/src)

So add to your `plugins.sbt`:

```scala
addSbtPlugin("io.superflat" % "lagompb-plugin" % "0.8.2")
```

and to your `build.sbt`:

```scala
libraryDependencies ++= Seq(
  "io.superflat" %% "lagompb-core" % "0.8.2",
  "io.superflat" %% "lagompb-core" % "0.8.2" % "protobuf" // this will add the necessary runtimes
)
```