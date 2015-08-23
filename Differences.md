## [Byte and Short literals](https://github.com/typelevel/scala/pull/12)

```scala
val x: Byte = 127z
val y: Short = 32767s
```

## [Primes at end of identifiers](https://github.com/typelevel/scala/pull/29)

```scala
val x' = 42
```

## [Currency symbols in identifiers](https://github.com/typelevel/scala/pull/48)

```scala
val £ = "Sterling"
val ¥ = "Yen"
```

## [-Zirrefutable-generator-patterns](https://github.com/typelevel/scala/pull/1)

The flag `-Zirrefutable-generator-patterns` makes pattern matches in left-hand sides of for-comprehensions irrefutable. For example, this code:

```scala
object Irrefutable {
  for {
    (x, _) <- Some((1, 2))
  } yield x
}
```

Without `-Zirrefutable-generator-patterns` will desugar into:

```scala
Some(scala.Tuple2(1, 2)).withFilter(((check$ifrefutable$1) => check$ifrefutable$1: @scala.unchecked match {
  case scala.Tuple2((x @ _), _) => true
  case _ => false
})).map(((x$1) => x$1: @scala.unchecked match {
  case scala.Tuple2((x @ _), _) => x
}))
```

But under `-Zirrefutable-generator-patterns`, the code will desugar into:

```scala
Some(scala.Tuple2(1, 2)).map(((x$1) => x$1 match {
  case scala.Tuple2((x @ _), _) => x
}))
```

This has a few practical differences:

* Without the flag, non-matching values will be filtered out
* With the flag, partial patterns will trigger a warning and `scala.MatchError` could be thrown at runtime
* Without the flag, you can't have patterns on the left hand side unless the right hand side has `withFilter`
* With the flag, desugaring generators in for-comprehension only needs `flatMap` and `map`; `withFilter` is used only for desugaring `if`.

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

## [Explicit type ascriptions required for implicits](https://github.com/typelevel/scala/pull/68)

Every implicit def, val or var now requires an explicit type ascription with the Z-flag `-Zexplicit-implicit-type-ascriptions`.

```
/tmp/explicit.scala:2: error: Implicit definitions must have an explicit type ascription
  implicit val noTypeAscription = 0
                                ^
```

## [Color REPL](https://github.com/typelevel/scala/pull/63)

![screen shot 2014-09-27 at 1 06 59 pm](https://cloud.githubusercontent.com/assets/37715/4431806/9e9cdae4-4679-11e4-84cb-3c97c2e813d7.png)

## [Type Lambdas](https://github.com/typelevel/scala/pull/71)

New syntax for type lambdas, removing the need to encode them as type projections:

Simple example:

```scala
trait Monad[M[_]]

// the old method using type projections
trait LeftMonad[R] extends Monad[({ type U[x] = Either[x, R] })#U]

// the new method, using an explicit type lambda
trait RightMonad[L] extends Monad[[y] => Either[L, y]]
```

Here are some other examples:

```scala
[x] => (x, x)
[x, y] => (x, Int) => y
[x[_]] => x[Double]
[+x, -y] => Function1[y, x]
```