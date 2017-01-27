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