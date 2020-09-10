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