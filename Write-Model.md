The Write Model in event sourcing/cqrs helps define the aggregate root, the various commands it handles, the events that are persisted and the aggregate state.

* [Commands](#commands)

* [Events](#events)

* [Aggregate State](#aggregate-state)

* [Commands Handlers](#commands-handlers)

* [Events Handlers](#events-handlers)

* [Aggregate](#aggregate)

## Commands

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

## Events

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

## Aggregate State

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

## Commands Handlers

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

## Events Handlers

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

## Aggregate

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