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

## Implementation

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
