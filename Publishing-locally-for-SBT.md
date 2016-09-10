# Update &mdash; the information on this wiki page is very out of date, please see the instructions for working with the new SBT build here: https://github.com/scala/scala#build-setup

Publish the updated libraries locally:

```sh
ant publish-local-opt -Dmaven.version.suffix="-typelevel"
```

Update your `build.sbt` with:

```scala
scalaVersion := "2.11.3-typelevel"

libraryDependencies += "org.scala-lang" % "scala-typelevel" % scalaVersion.value

resolvers += Resolver.mavenLocal
```