# Resource cleaning - Java 7 and above
## try-with-resources

```Java
       static String readFirstLineFromFile(String path) throws IOException {
	    try (FileReader fr = new FileReader(path);
	         BufferedReader br = new BufferedReader(fr)) {
	        return br.readLine();
	    }
	}	
```

For our own implementations involving i/o etc we can implement Closable interface and do the resource cleaning there, so that implementation can be used in `try-with-resources`

## Closable interface

```Java
class Demo implements Closeable {
    void show() { System.out.println("inside show"); }
    public void close()
    {
        System.out.println("Closing and resource cleaning code");
    }
}
```
then this can be used in `try-with-resources`

```Java
try (Demo d = new Demo(); Demo1 d1 = new Demo1()) {
   int x = 10 / 0;
   d.show();
} catch (ArithmeticException e) {
  System.out.println(e);
}
```

## Java 9 Cleaner class - in place of `finalize()`

* The most efficient use is to explicitly invoke the [clean](https://docs.oracle.com/javase/9/docs/api/java/lang/ref/Cleaner.Cleanable.html#clean--) method when the object is closed or no longer needed
* Note that the cleaning action must not refer to the object being registered. If so, the object will not become phantom reachable and the cleaning action will not be invoked automatically
* The behavior of cleaners during [System.exit](https://docs.oracle.com/javase/9/docs/api/java/lang/System.html#exit-int-) is implementation specific. No guarantees are made relating to whether cleaning actions are invoked or not
* Typically the cleaning actions should be very quick to execute and not block. If the cleaning action blocks, it may delay processing other cleaning actions registered to the same cleaner. All cleaning actions registered to a cleaner should be mutually compatible
```Java
    public class CleaningExample implements AutoCloseable {
        // A cleaner, preferably one shared within a library
        private static final Cleaner cleaner = <cleaner>;

        static class State implements Runnable {

            State(...) {
                // initialize State needed for cleaning action
            }

            public void run() {
                // cleanup action accessing State, executed at most once
            }
        }

        private final State;
        private final Cleaner.Cleanable cleanable

        public CleaningExample() {
            this.state = new State(...);
            this.cleanable = cleaner.register(this, state);
        }

        public void close() {
            cleanable.clean();
        }
    }
```

[Example](https://github.com/lokeshgupta1981/Core-Java/tree/master/src/main/java/com/howtodoinjava/cleaner)

# Collection framework

Collection framework has two inerfaces
* Collection interface `java.util.Collection`
* Map interface `java.util.Map`

## Collection interface `extends Iterable`
* `List`
* `Set`
* `Queue`
* `Dequeue` - insertion and removal of elements from both ends. It implants the properties of both `Stack` and `queue`

### List

| ArrayList | LinkedList |
|-----------|------------|
| Backed by dynamic array | Backed by doubly linked list |
| Not efficient for manipulation of data | Efficient for add/update/remove |
| Provides random access to elements | No random access to elements |
| Consume less memory | Take more memory to store objects as well as addresses |

| List | Set |
|----|----|
| Allow duplicates | Does not allow duplicates |
| Ordered collection | Unordered collection |
| Based on single legacy class Vector | Does not have legacy class |
| Allow any number of `null` values | Allows only one null element |

### Set

| HashSet | TreeSet |
|-----|------|
| No order | Maintains ascending order |
| Backed by HashTable (HashMap) | Backed by Tree structure (TreeMap) |
|

## Map interface - Key | Value pair
* `Map`
* `SortedMap`




