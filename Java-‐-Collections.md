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

* `LinkedHashSet` -  It maintains a doubly-linked list running through all of its entries. This implementation spares its clients from the unspecified, generally chaotic ordering provided by [HashSet](https://docs.oracle.com/javase/8/docs/api/java/util/HashSet.html), without incurring the increased cost associated with [TreeSet](https://docs.oracle.com/javase/8/docs/api/java/util/TreeSet.html)
* `ConcurrentSkipListSet` - Keeps sorted order. Backed by `ConcurrentSkipListMap`. loh(n) contains, add, remove operations
* `CopyOnWriteArraySet` - Backed by [CopyOnWriteArrayList](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/CopyOnWriteArrayList.html). Suitable for set size generally stay small, read-only operations and need to prevent interference among threads during traversal. `add` `set` `remove` operations are very expensive as it usually entail copying the entire underlying array. Traversal via iterators is fast and cannot encounter interference from other threads. This implementation employs an efficient non-blocking algorithm based on one described in [Simple, Fast, and Practical Non-Blocking and Blocking Concurrent Queue Algorithms](http://www.cs.rochester.edu/u/michael/PODC96.html) by Maged M. Michael and Michael L. Scott.

### Queue
* `ArrayBlockingQueue` - A bounded [blocking queue](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/BlockingQueue.html) backed by an array. Fixed-sized array holds elements inserted by producers and extracted by consumers. Once created, the capacity cannot be changed.
* `ConcurrentLinkedQueue` - An unbounded thread-safe [queue](https://docs.oracle.com/javase/8/docs/api/java/util/Queue.html) based on linked nodes. This is appropriate choice when many threads will share access to a common collection. Like most other concurrent collection implementations, this class does not permit the use of null elements.
* `DelayQueue` - An unbounded [blocking queue](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/BlockingQueue.html) of Delayed elements, in which an element can only be taken when its delay has expired.
* `LinkedTransferQueue` - An unbounded [TransferQueue](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/TransferQueue.html) based on linked nodes. This queue orders elements FIFO (first-in-first-out) with respect to any given producer
* `PriorityBlockingQueue` - An unbounded [blocking queue](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/BlockingQueue.html) that uses the same ordering rules as class [PriorityQueue](https://docs.oracle.com/javase/8/docs/api/java/util/PriorityQueue.html) and supplies blocking retrieval operations.

## Map interface - Key | Value pair

* `Map`
* `SortedMap`

### Map

* `HashMap`
* `LinkedHashMap` - Hash table and linked list implementation of the Map interface, with predictable iteration order.  Maintains a doubly-linked list running through all of its entries. Ordering is provided without incurring the increased cost associated with [TreeMap](https://docs.oracle.com/javase/8/docs/api/java/util/TreeMap.html)
* `ConcurrentHashMap`
* `TreeMap` - A Red-Black tree based [NavigableMap](https://docs.oracle.com/javase/8/docs/api/java/util/NavigableMap.html) implementation. The map is sorted according to the [natural ordering](https://docs.oracle.com/javase/8/docs/api/java/lang/Comparable.html) of its keys, or by a [Comparator](https://docs.oracle.com/javase/8/docs/api/java/util/Comparator.html)
* `WeakHashMap` - Map interface, with weak keys. An entry in a WeakHashMap will automatically be removed when its key is no longer in ordinary use

## Best Practices

* Always use interface type when declaring collection variable
* Use `isEmpty()` instead of `size()` when checking for emptiness
* Always return `empty` collections rather than `null`
* Prefer to use `Iterator` or `for-each` instead of traditional `for` loop. For-each is fail-fast
* When possible make sure to mention the capacity of the collection at the declaration time
* 