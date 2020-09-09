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

### What do we mean by simple events and commands handlers?

* Commands handlers : given current state of an entity and some command, validate the command and return an event (or fail). So we can depict a command handler as follow: `(Command, State) => Event`.

* Events handlers: given current state of an entity and an event, return a new state for that entity (never fail!). So we can depict an event handler as follow: `(Event, State) => State`.

As much as these concepts are sweetly handled in [Lagom](https://www.lagomframework.com/documentation/1.6.x/scala/Home.html) they do not make it flexible for a developer to focus solely on the business logic because he has to deal with some Akka concepts.

So we believe given the developer simple interfaces with very limited Akka concepts can enhance velocity in implementation and in testing by merely focusing on what is at stake which is the business model. Of course some [Google Protocol Buffers](https://developers.google.com/protocol-buffers) knowledge are needed.

We will see in the upcoming sections how one can easily implement an events and commands handlers.

## Get Started

There are only two libraries that are required:

* [lagompb-core](https://search.maven.org/search?q=a:lagompb-core_2.13) which comes bundled with the necessary runtimes and protobuf generators.

* [lagompb-plugin](https://search.maven.org/search?q=a:lagompb-plugin) which comes bundled with the necessary sbt plugins required.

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

## Write Model Implementation

The Write Model in event sourcing/cqrs helps define the aggregate root, the various commands it handles, the events that are persisted and the aggregate state.

### Commands

There are defined using [Google Protocol Buffers](https://developers.google.com/protocol-buffers). 

Example:

```proto
syntax = "proto3";

package account;

message OpenBankAccount {
    string company_uuid = 1;
    string account_id = 2;
    double balance = 3;
    string account_owner = 4;
}
```

### Events

There are defined using [Google Protocol Buffers](https://developers.google.com/protocol-buffers). 

Example:

```proto
syntax = "proto3";

package account;

message AccountOpened {
    string company_uuid = 1;
    string account_id = 2;
    double balance = 3;
    string account_owner = 4;
}
```

### Aggregate State

As commands and events the aggregate state is defined using [Google Protocol Buffers](https://developers.google.com/protocol-buffers).

Example:

```proto
syntax = "proto3";

package account;

message BankAccount {
    string account_id = 1;
    double account_balance = 2;
    string account_owner = 3;
    bool is_closed = 4;
}
``` 

### Commands Handlers

Commands handlers are the meat of the aggregate. They encode the business rules of your entity/aggregate and act as a guardian of the aggregate/entity consistency. Commands handlers must first validate that the incoming command can be applied to the current model state. 

[lagom-pb](https://github.com/super-flat/lagom-pb) makes at the developer disposal two abstract classes that can help implement a commands handler:

* `io.superflat.lagompb.CommandHandler`

*  `io.superflat.lagompb.TypedCommandHandler[S]` where `S` is the generated scala case class from the state proto definition. See [state section](#aggregate-state)

We recommend to use the `io.superflat.lagompb.TypedCommandHandler[S]`.

Example:

```scala
class AccountCommandHandler(actorSystem: ActorSystem) extends TypedCommandHandler[BankAccount](actorSystem) {

  override def handleTyped(command: GeneratedMessage, currentState: BankAccount, currentMetaData: MetaData): Try[CommandHandlerResponse] = {
    command match {
      case o: OpenBankAccount => ???
      case r: ReceiveMoney => ???
      case t: TransferMoney => ???
      case g: GetAccount => ???
    }
  }
}
```

As one can see testing this handler will be like a piece of cake for any developer. No need of any Akka stuff.

### Events Handlers

Event handlers mutate the **_state_** of the Aggregate by applying the events to it. 

Event handlers must be pure functions. This allows them to be tested without the need of the whole Akka system.

One can implement an events handler in [lagom-pb](https://github.com/super-flat/lagom-pb) by extending one of the following abstract classes:

- `io.superflat.lagompb.EventHandler`

- `io.superflat.lagompb.TypedEventHandler[S]` must be extended where `S` is the generated scala case class from the state proto definition. See [state section](#aggregate-state)

We recommend to use the `io.superflat.lagompb.TypedEventHandler[S]`

Example:

```scala
class AccountEventHandler(actorSystem: ActorSystem) extends TypedEventHandler[BankAccount](actorSystem) {

  override def handleTyped(event: scalapb.GeneratedMessage, state: BankAccount, eventMeta: MetaData): BankAccount = {
    event match {
      case a: AccountOpened => ???
      case m: MoneyReceived => ???
      case t: MoneyTransferred => ???
      case _ => ???
    }
  }
}
```

As one can see testing this handler will be like a piece of cake for any developer. No need of any Akka stuff.

### Aggregate

The aggregate root or model is defined in terms of **_Commands_**, **_Events_**, and **_State_** in the world of ES/CQRS and that has been the approach taken by [lagom-pb](https://github.com/super-flat/lagom-pb). 

The aggregate root must extend the `io.superflat.lagompb.AggregateRoot`

There are only four attributes to define:

* Commands handler. See [commands handler section](#commands-handlers)

* Events handler. See [events handler section](#events-handlers)

* Initial state

* Aggregate name

Example:

```scala
final class AccountAggregate(
  actorSystem: ActorSystem,
  commandHandler: TypedCommandHandler[BankAccount],
  eventHandler: TypedEventHandler[BankAccount],
  initialState: BankAccount,
  encryptionAdapter: EncryptionAdapter
) extends AggregateRoot(actorSystem, commandHandler, eventHandler, initialState, encryptionAdapter) {

  override def aggregateName: String = "Account"
}
```

And that is how you define an Aggregate/Persistence Entity in [lagom-pb](https://github.com/super-flat/lagom-pb). Ahoy!!! this is a piece of cake 🎉 

## Read Model Implementation

### Overview

The read model help create another view of the data that is tailored to the queries that the service provides. Via the read model, the events persisted on the write model are made available to create that other view of the data. Bear in mind this is eventual consistent.

It’s also responsible for tracking which events it has handled. This is done using offsets.

Each event produced by a persistent entity has an offset. Event processing happens exactly once for each event.

[lagom-pb](https://github.com/super-flat/lagom-pb) makes use of [Akka Projection](https://doc.akka.io/docs/akka-projection/current/index.html) to facilitate the implementation of the readside. The developer does not need to know anything about Akka Projection.

With [lagom-pb](https://github.com/super-flat/lagom-pb) read model, one can implement as many as he/she wants read model depending upon his/her need. For instance an application can have a read model implementation for a specific event to send emails and an another read model implementation for another event to handle auditing.

Another notable feature of [lagom-pb](https://github.com/super-flat/lagom-pb) read model is that it makes it available the corresponding state of each event processed. So there is no need for an application developer to do some kind of map/reduce operation on events to get the current state in point in time.

There is also available the event/state meta which at the moment encompasses:

- the aggregate unique identifier

- the revision number which can help for instance know the number of iterations the aggregate state has been altered.

- the revision date which only gives you the date of the latest revision number.

The last piece of the [lagom-pb](https://github.com/super-flat/lagom-pb) read model is the ability to push processed events into kafka.

### Implementation

You will need to add to your `build.sbt`:

```scala
libraryDependencies ++= Seq(
 "io.superflat" %% "lagompb-readside" % "0.8.2"
)
```

These beautiful functionalities are baked into the following two classes that are required to implement a read model.

- `io.superflat.lagompb.readside.ReadSideProcessor`

- `io.superflat.lagompb.readside.TypedReadSideProcessor` 

- `io.superflat.lagompb.readside.KafkaPublisher`

We recommend the use of the `io.superflat.lagompb.readside.TypedReadSideProcessor` for non kafka related events processing.

Example:

```scala
class AccountReadProcessor(
    actorSystem: ActorSystem,
    repository: AccountRepository,
    encryptionAdapter: EncryptionAdapter
)(implicit ec: ExecutionContext)
    extends TypedReadSideProcessor(encryptionAdapter)(ec, actorSystem.toTyped) {

  override def handleTyped(event: GeneratedMessage, eventTag: String, state: GeneratedMessage, metaData: MetaData): DBIO[Done] = {
    log.info(s"Processing event from Tag ${eventTag}")

    event match {
      case e: AccountOpened => ???
      case e: MoneyTransferred => ???
      case _ => ???
    }
  }
```

## Rest API Implementation

To implement a REST API you will need to define a service definition and implement that service definition. 

This helps interact with both the [Write Side](#write-model-implementation) and the [Read Side](#read-model-implementation).

* To define the service definition you will extend the following trait: `io.superflat.lagompb.BaseService`.

Example:

```scala
trait AccountService extends BaseService {

  def openAccount: ServiceCall[OpenAccountRequest, ApiResponse]
  def transferMoney(accountId: String): ServiceCall[TransferMoneyRequest, ApiResponse]
  def receiveMoney(accountId: String): ServiceCall[ReceiveMoneyRequest, ApiResponse]
  def getAccount(accountId: String): ServiceCall[NotUsed, ApiResponse]

  override val routes: Seq[Descriptor.Call[_, _]] = Seq(
    restCall(Method.POST, "/api/accounts", openAccount _),
    restCall(Method.PATCH, "/api/accounts/:accountId/transfer", transferMoney _),
    restCall(Method.PATCH, "/api/accounts/:accountId/receive", receiveMoney _),
    restCall(Method.GET, "/api/accounts/:accountId", getAccount _)
  )
}
```

* Then you implement the service definition by extending the following abstract class `io.superflat.lagompb.BaseServiceImpl` mixed in with the previous service definition defined.

Example:

```scala
class AccountServiceImpl(
  clusterSharding: ClusterSharding,
  persistentEntityRegistry: PersistentEntityRegistry,
  aggregate: AggregateRoot
)(implicit ec: ExecutionContext)
    extends BaseServiceImpl(clusterSharding, persistentEntityRegistry, aggregate){

  // your implementation goes in here
}
```

## gRPC Implementation

The gRPC is an interface that helps interact with both the [Write Side](#write-model-implementation) and the [Read Side](#read-model-implementation) using gRPC service calls.

### Implementation

* Define your gRPC services as explained [here](https://grpc.io/docs/what-is-grpc/)

* Add the following lines to your `build.sbt` file:

```scala
PB.protoSources in Compile := Seq(file(<path-to-your-proto-definitions>))
PB.includePaths in Compile ++= Seq(file(<path-to-your-include>))
akkaGrpcGeneratedLanguages := Seq(AkkaGrpc.Scala),
akkaGrpcExtraGenerators in Compile += PlayScalaServerCodeGenerator,
akkaGrpcExtraGenerators in Compile += PlayScalaClientCodeGenerator,
akkaGrpcCodeGeneratorSettings += "server_power_apis",
akkaGrpcCodeGeneratorSettings := akkaGrpcCodeGeneratorSettings.value.filterNot(_ == "flat_package")

```

* From the root folder of your project run `sbt clean compile` to generate the grpc scala traits.

* Implement the generated traits by injecting the following `akka.cluster.sharding.typed.scaladsl.ClusterSharding` and `com.lightbend.lagom.scaladsl.persistence.PersistentEntityRegistry` and mixed in with `io.superflat.lagompb.BaseGrpcServiceImpl` to be able to interact with the domain model implementation.

Example:

```scala
class AccountGrpcServiceImpl(
  sys: ActorSystem,
  val clusterSharding: ClusterSharding,
  val aggregateRoot: AggregateRoot
)(implicit ec: ExecutionContext)
    extends AbstractAccountGrpcServicePowerApiRouter(sys)
    with BaseGrpcServiceImpl{

    // your implementation goes in here
}
```

## Configuration

Every [lagom-pb](https://github.com/super-flat/lagom-pb) based application must include the `lagompb.conf` into the given `application.conf`. 

Kindly check the `lagompb.conf` file to see the various environment variables and configuration settings that can be overridden in the `application.conf`.

For the readSide implementation kindly check the `reference.conf` of **_lagompb-readside package_** to see the various environment
variables and configuration settings that can be overridden in the `application.conf`.

## Deployment

The deployment is done like any lagom, akka or play application.

## Instrumentation

[lagom-pb](https://github.com/super-flat/lagom-pb) comes bundled with an instrumentation library [Kamon](https://kamon.io/). To turn on the instrumentation you can set this `lagompb.instrumentation.enabled=true` in your `application.conf`. 

At the moment if you implement both REST and gRPC only the instrumentation for gRPC endpoints are properly captured. This is due to some issue with Kamon handling both HTTP/1  and HTTP/2 requests at the same time.