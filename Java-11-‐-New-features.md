## Nest-based access control
Nests allow nested classes, which are part of the same enclosing class but are compiled into different class files, to access each other's private members without the need for compilers to insert synthetic accessibility-broadening bridge methods. This is a Java class bytecode level change.

## A No-Op GC
It allocates new memory but never recycles it. Once the application exhausts the available Java heap, the JVM shuts down. It means, Epsilon will allow your application to run out of memory and crash. 
Good for testing performance of the application

```Java
XX:+UnlockExperimentalVMOptions
-XX:+UseEpsilonGC
```

```Java
-XX:HeapDumpOnOutOfMemoryError
-XX:OnOutOfMemoryError= <command to run on OOM>
```

## ZGC
Which promises to manage large heaps with high throughput and short pause times.
- Pause times shall not exceed 10 ms
- Handle heaps ranging from a few hundred megabytes to multi terabytes in size
- Pause times do not increase with the size of the heap or live-set.

## HTTP Client 
- Standardized API based on `java.net.http`. Supports WebSockets also

## Local variable syntax for Lambda parameters

```Java
var str = "Java 10"; // infers String
var list = new ArrayList<String>(); // infers ArrayList<String>
var stream = list.stream(); // infers Stream<String>s
var bos = new ByteArrayOutputStream();

//Java 11

(var a, var b) -> a + b
```

## Unicode 10 support

## Flight Recorder (Now open source)
Java Flight Recorder (JFR) is a profiling tool that collects data about events during the execution of a Java application in Java Virtual Machine (JVM). JFR is integrated into the JVM and part of the JDK distribution.

```Java
java -XX:+UnlockCommercialFeatures -XX:+FlightRecorder -XX:StartFlightRecording=duration=200s,filename=recording.jfr
  -cp ./out/ com.techgeeknext.flightrecorder.FlightRecTest
```
The jcmd tool also allows registration of events to start
```Java
jcmd 4532 JFR.start duration=70s filename=recording.jfr
```

```Java
JFR.start
JFR.check
JFR.stop
JFR.dump
```
## Transport Layer Security (TLS) 1.3
TLS 1.3 is a major revision of the TLS protocol and provides significant security and performance improvements over previous versions.


