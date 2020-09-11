[Lagom](https://www.lagomframework.com/documentation/1.6.x/scala/Home.html) is a battle-tested framework, offering great development environment out of the box, easy deployment configuration and great documentation about Event Sourcing and CQRS which is not trivial for the average engineer.

So [lagom-pb](https://github.com/super-flat/lagom-pb) adds to [Lagom](https://www.lagomframework.com/documentation/1.6.x/scala/Home.html) a set of tools that can make the development of both REST and gRPC micro-services even easier by:

1. Hiding all the distractions of [Akka](https://doc.akka.io/docs/akka/current/typed/persistence.html#event-sourcing) concepts when necessary

1. Allowing simple and by the book events and commands handler

1. Using [Google Protocol Buffers](https://developers.google.com/protocol-buffers) for the definitions of commands, events and state and making use of the same for REST API requests and response

1. Offering out of the box simple instrumentation using [Kamon](https://github.com/kamon-io/Kamon)

### What do we mean by simple events and commands handlers?

* Commands handlers : given current state of an entity and some command, validate the command and return an event (or fail). So we can depict a command handler as follow: `(Command, State) => Event`.

* Events handlers: given current state of an entity and an event, return a new state for that entity (never fail!). So we can depict an event handler as follow: `(Event, State) => State`.

As much as these concepts are sweetly handled in [Lagom](https://www.lagomframework.com/documentation/1.6.x/scala/Home.html) they do not make it flexible for a developer to focus solely on the business logic because they have to deal with some Akka concepts.

So we believe given the developer simple interfaces with very limited Akka concepts can enhance velocity in implementation and in testing by merely focusing on what is at stake which is the business model. Of course some [Google Protocol Buffers](https://developers.google.com/protocol-buffers) knowledge are needed.

We will see in the upcoming sections how one can easily implement an events and commands handlers.