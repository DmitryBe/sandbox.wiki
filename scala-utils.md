### measure code execution time

```scala
def time[R](unit: String = "ms")(block: => R): R = { 
    val t0 = System.nanoTime()
    val result = block    // call-by-name
    val t1 = System.nanoTime()
    val execTime = t1 - t0
    val execTimeConverted = unit match {
        case "ns" => execTime
        case "mic" => execTime /1e3
        case "ms" => execTime /1e6
        case "sec" => execTime /1e9
        case _ => execTime
    }
    println(s"Elapsed time: $execTimeConverted $unit")
    result
}
 
 
// example
time(unit="ms"){
    println("code to execute")
}
```

### unbox Future[Option]

1. for comprehension
```scala
// assume we have functions with output Future[Option]
val fa: Future[Option[String]] = Future{throw new Exception("result1")}
val fb: Future[Option[String]] = Future(Some("result2"))
 
// transform Future[Option] -> Future[(String,..)]
val result = for{
  Some(a) <- fa
  Some(b) <- fb
} yield (a,b)
 
// expected: Future[(String, String)]
result map {
  x => println(s"values: ${x._1} : ${x._2}")
} recover {
  case e: Throwable => println(s"error: ${e.getMessage}")
}
```

2. pipeline
```scala
// pipe
// getId -> getContext -> Future[String]
 
def getId: Future[Option[Int]] = Future(Some(1)) //Future.failed(new Exception("cannot get id"))
def getContext(id: Int): Future[Option[String]] = Future(Some(s"context: $id"))
 
// pipe using comprehensions
val contextF = for{
  Some(id) <- getId
  Some(ctx) <- getContext(id)
} yield ctx
 
// contextF: Future[String]
contextF map {
  ctx => println(s"context is: $ctx")
} recover {
  case e: Throwable => println(s"error: ${e.getMessage}")
}
```

3. loan pattern
```scala
// Future[Option[T]] -> Future[T]
def flattenFuture[T, R](futureOptionBlock: Future[Option[T]])
                       (foundBlock: T => Future[R])
                       (implicit noneException: ()=> Exception): Future[R] = {
  futureOptionBlock flatMap {
    case Some(found) =>
      foundBlock(found)
    case None =>
      throw noneException()
  }
}
 
def getId: Future[Option[Int]] = Future(Some(1)) //Future.failed(new Exception("cannot get id"))
def getContext(id: Int): Future[Option[String]] = Future(Some(s"context: $id"))
 
// exception type when Option contains None
class NoneException extends Exception
implicit def riseExceptionIfOptionIsNone() = new NoneException
 
 
// similar to comprehension
val contextF = getFuture(getId){ id =>
  getFuture(getContext(id)){ ctx =>
    Future.successful(ctx)
  }
}
 
// contextF: Future[String]
contextF map { r =>
  println(s"context: ${r}")
}
 
// recover plan
contextF.recover {
  case e: NoneException =>
    println(s"option is none")
  case e: Throwable =>
    println(s"error: ${e.getMessage}")
}
```

4. loan pattern (advanced)
```scala
case class Identity(id: Int, data: String)
case class Context(id: Int, ctxId: String, data: String)
 
// -> Future[Option[T]]
def getId(id: Int): Future[Option[Identity]] = Future(None) //Future.failed(new Exception("cannot get id"))
def getContext(id: Int): Future[Option[Context]] = Future(Some(Context(1, "001", "some ctx data"))) //Future.failed(new Exception("cannot get id"))
 
// custom exceptions
case class IdNotFoundException(id: Int) extends Exception
case class CtxNotFoundException(id: Int) extends Exception
 
// transformation pipe:
// id: Int -> Future[Option[]] -> Future[Context]
val boxF = flattenFuture(getId(1)){ id =>
  flattenFuture(getContext(id.id)) { ctx =>
    Future.successful(ctx)
  }(()=>CtxNotFoundException(id.id))
}(()=>IdNotFoundException(1))
 
// map result if future success && Context exist
boxF map {
  ctx => println(s"result: ${ctx.ctxId} : ${ctx.data}")
}
 
// recover plan
boxF recover {
 
  case e: IdNotFoundException =>
    // getId returned None
    println(s"error; id not found id: ${e.id}")
 
  case e: CtxNotFoundException =>
    // getContext returned None
    println(s"error; ctx not found: ${e.id}")
 
  case e: Throwable =>
    // any future failed
    println(s"generic error: ${e.getMessage}")
}
```