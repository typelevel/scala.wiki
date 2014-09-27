## [Byte and Short literals](https://github.com/typelevel/scala/pull/12)

## [Primes at end of identifiers](https://github.com/typelevel/scala/pull/29)

## [-Zirrefutable-generator-patterns](https://github.com/typelevel/scala/pull/1)

## [@implicitAmbiguous annotation](https://github.com/typelevel/scala/pull/32)

It's now possible to customize the error message given upon an ambiguous implicit error. This is feature request [SI-6806](https://issues.scala-lang.org/browse/SI-6806):

```scala
object Ambiguous {
  @typelevel.annotation.implicitAmbiguous("any2stringadd is disabled for ${A}")
  implicit def any2stringaddamb1[A](self: A): any2stringadd[A] = ???

  List(1, 2, 3) + "two"
}
```

Gives:

```
/tmp/Ambiguous.scala:5: error: any2stringadd is disabled for List[Int]
  List(1, 2, 3) + "two"
      ^
/tmp/Ambiguous.scala:5: error: value + is not a member of List[Int]
  List(1, 2, 3) + "two"
                ^
```

## [Color REPL](https://github.com/typelevel/scala/pull/63)

![screen shot 2014-09-27 at 1 06 59 pm](https://cloud.githubusercontent.com/assets/37715/4431806/9e9cdae4-4679-11e4-84cb-3c97c2e813d7.png)
