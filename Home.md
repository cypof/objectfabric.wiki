## Introduction

Welcome to this Wiki. It will quickly get you started with ObjectFabric, going through an overview of its architecture, API and samples. The remaining sections delve into the internals, and summarize the development status of each feature and extension.

Please first read the [overview](http://objectfabric.com) if you have not already.

## Table of Contents

<ol>
 <li><a href="wiki/Home#wiki-architecture">Architecture</a></li>
 <li><a href="wiki/Home#wiki-api">API</a></li>
 <ol>
  <li><a href="wiki/Home#wiki-connectivity">Connectivity</a></li>
  <li><a href="wiki/Home#wiki-immutable">Immutable Objects</a></li>
  <li><a href="wiki/Home#wiki-transactional">Transactional Objects</a></li>
  <ol>
   <li><a href="wiki/Home#wiki-arrays">Arrays and Collections</a></li>
   <li><a href="wiki/Home#wiki-custom">Custom Objects</a></li>
  </ol>
  <li><a href="wiki/Home#wiki-replication">Replication</a></li>
  <li><a href="wiki/Home#wiki-persistence">Persistence</a></li>
  <li><a href="wiki/Home#wiki-transactions">Transactions</a></li>
  <li><a href="wiki/Home#wiki-reference">Reference</a></li>
 </ol>
 <li><a href="wiki/Home#wiki-gettingStarted">Getting Started</a></li>
 <ol>
  <li><a href="wiki/Home#wiki-gettingStarted_hello">Hello World</a></li>
  <li><a href="wiki/Home#wiki-gettingStarted_model">Object Model</a></li>
  <li><a href="wiki/Home#wiki-gettingStarted_replication">Replication</a></li>
  <li><a href="wiki/Home#wiki-gettingStarted_stores">Stores</a></li>
  <li><a href="wiki/Home#wiki-gettingStarted_indexes">Indexes</a></li>
  <li><a href="wiki/Home#wiki-gettingStarted_transactions">Transactions</a></li>
  <li><a href="wiki/Home#wiki-gettingStarted_methods">Methods</a></li>
  <li><a href="wiki/Home#wiki-gettingStarted_tls">TLS</a></li>
  <li><a href="wiki/Home#wiki-gettingStarted_versioning">Versioning</a></li>
 </ol>
 <li><a href="wiki/Home#wiki-samples">Samples</a></li>
 <ol>
  <li><a href="wiki/Home#wiki-images">Images</a></li>
  <li><a href="wiki/Home#wiki-chess">Chess</a></li>
 </ol>
 <li><a href="wiki/Home#wiki-deploy">Deploy on EC2 in one (double) click</a></li>
 <li><a href="wiki/Home#wiki-internals">Internals</a></li>
 <ol>
  <li><a href="wiki/Home#wiki-stm">Transactional Memory</a></li>
  <ol>
   <li><a href="wiki/Home#wiki-handling">Handling Failures</a></li>
   <li><a href="wiki/Home#wiki-concurrent">Concurrent Programming</a></li>
   <li><a href="wiki/Home#wiki-performance">Performance</a></li>
  </ol>
  <li><a href="wiki/Home#wiki-extensions">Extensions</a></li>
 </ol>
 <li><a href="wiki/Home#wiki-status">Development Status</a></li>
</ol>

## <a name="architecture">Architecture</a>

ObjectFabric is primarily a Java library. It is symmetric between clients and servers and does not have complex dependencies, so that it can be recompiled to other platforms. [Google Web Toolkit](http://code.google.com/webtoolkit) compiles it to JavaScript so it can run in-browser, and [IKVM](http://www.ikvm.net) to .NET and [MonoTouch](http://xamarin.com/monotouch) for native execution on the Microsoft ecosystem and iOS. It is lightweight and packaged as a single jar for Java and dll for .NET.

![Overview](wiki/images/overview.png)

Each platform gets a different communication layer. The Java version features a high-performance NIO implementation which can establish and receive direct socket connections. It also accepts connections over http from the Google Web Toolkit and JavaScript versions, which use cross-domain XMLHttpRequest long polling, or WebSocket. Asynchronous sockets are used on .NET. All versions implement TLS encryption using their respective native platform support.

![Architecture](wiki/images/architecture.png)

Dependencies can be added through extensions. Extensions can plug into the change tracking mechanism, e.g. for automatic logging. Each platform supports a different set of extensions, e.g. a Java process can use a Lucene connector to do full-text search over objects, while a Windows Phone 7 application can use a SQL CE based extension for persistence.

## <a name="api">API</a>

### <a name="connectivity">Connectivity</a>

Here is an example of establishing a socket connection between two Java processes. Each side can then send objects using the `send` method and receive them on their `onReceived` callback.

![API](wiki/images/api.png)

This code is very similar on other platforms. On GWT you need to use an HTTPClient instead of SocketClient, and on .NET callbacks are replaced by delegates. All implementations can communicate with any other as the format is shared.

### <a name="immutable">Immutable Objects</a>

Applications can exchange messages as text, encoded by your application in e.g. JSON or XML. In addition to strings, ObjectFabric can transfer several other basic types like dates or byte arrays, and transactional objects. When receiving an object over a network, the appropriate type is picked for the local platform. E.g. if a JVM sends a Date to a .NET process, it will be deserialized as the closest DateTime value. The list of basic types and relations between Java/GWT and .NET types can be found in class `com.objectfabric.ImmutableClass`.

Basic types are considered immutable. ObjectFabric divides objects into two categories, immutable and transactional. Most basic types, like strings or dates, are made really immutable by type systems. Others, like byte arrays are not, but ObjectFabric does not track or replicate their changes.

ObjectFabric also does not track identity for immutable objects. When sent to another process, they are fully deserialized into a new remote instance each time, as is usual for messages. It is possible to plug-in custom serializers to support additional immutable types. ObjectFabric provides for example a JavaSerializer class that allows any java.io.Serializable object to be sent as a message, but only between JVMs.

### <a name="transactional">Transactional Objects</a>

ObjectFabric provides special objects that support replication, persistence and transactions. They are referred to as transactional objects and extend `com.objectfabric.TObject`. Changes on a TObject are tracked as soon as it is instantiated, and streamed to processes and stores it has been sent to or loaded from.

In a distributed setting, transactional objects maintain unique identities. Each process can have one replica of an object. Each replica is a full copy and offers the same read and write performance as the master instance. For writes, an acknowledgement callback can be passed to be invoked when replication is complete.

Unlike many data grids or distributed caches, ObjectFabric does not constrain developers to a key/value or tree-shaped data model. Transactional objects can freely reference each other, and form graphs including collections as required by object-oriented design.

#### <a name="arrays">Arrays and Collections</a>

ObjectFabric provides a set of transactional arrays and collections. Like immutable types, when sent over the network, they are materialized on the other end using the implementation that corresponds to the local platform.

- Array-equivalents for each supported immutable type and for transactional objects.
    - Java & GWT: TArray[Type] set of classes.
    - .NET: generic TArray class.
- Lists
    - Java & GWT: class TList implements interface List.
    - .NET: TList implements interface IList.
- Hash Sets
    - Java & GWT: TSet implements interface Set.
    - .NET: TSet implements interface ISet.
- Hash Maps
    - Java & GWT: TMap implements interface Map.
    - .NET: TDictionary implements interface IDictionary.
- Lazy Maps
    - Java & GWT: LazyMap is a subset of Map.
    - .NET: LazyDictionary is a subset of IDictionary.

JavaScript equivalents are in construction. Collections behave as closely as possible to usual implementations like ArrayList or Dictionary. LazyMap and LazyDictionary are simplified maps that load values on demand. If a process receives a lazy map from a server or loads one from a store, its content is not retrieved initially. Values are loaded on demand one key at a time.

It is possible to get notified of changes by registering listeners. Here is an example of change notification on a transactional map:

    // Register a listener on the map
    map.addListener(new KeyListener() {

        // A key has been put in the map
        public void onPut(Object key) {
            // Returns "value"
            map.get(key);
        }

        ...
    }

If an entry is added to the map by executing `map.put("key", "value")`, potentially on another thread or process, the listener will be invoked. In Java, arrays accept instances of FieldListener, lists instances of ListListener, and maps and sets instances of KeyListener. On .NET, they implement INotifyCollectionChanged instead, which enables data-binding. Listeners and events are invoked on a thread pool by default, but an executor can be provided, e.g. to execute all callbacks on a UI thread.

#### <a name="custom">Custom Objects</a>

New classes can be defined through code generation. ObjectFabric's code generator takes a class definition as an XML file or SQL data model, and generates Java or C# code. We are currently working on additional input methods, like DSLs and reflection-based tools, e.g. to generate classes that implements given interfaces. Code generation might feel cumbersome but it is actually a convenient and powerful way to express a data model. Here is an overview that also highlights arguments for why code generation makes sense in this case.

* Design your data model once, and use it on any platform. Each code version gets the right conventions (e.g. getters and setters on Java/GWT, properties and INotifyPropertyChanged for data-binding on .NET), so that you get optimal tooling and debugging support. The GWT version in particular needs to be generated as it does not support runtime operations like byte-code weaving, and lacks reflection for attribute-based declarations.
* Code generation saves you from a lot of boilerplate code. One line of XML generates a getter and setter, static metadata to replace reflection on GWT, transaction support, and typed serialization code to validate input streams and for absolute best performance.
* Method overloads. ObjectFabric allows methods to be defined as part of an object model. Again, one line of XML generates several overloads, e.g. synchronous, asynchronous, and with a custom Executor to run the method on. The implementation side of each method also gets two forms, synchronous and asynchronous to let you write the best implementation.
* A data model definition is not a general purpose language, it only accepts fields and methods. This can be better supported by custom tools. E.g. the XML format has a XML Schema that your editor can use to suggest attributes and show errors as you type.
* Models can be defined programmatically. The generator is designed to be easy to drive from code, as shown in the samples, e.g., to build tools to import existing data model, or to develop DSLs.

For platform independence and performance, class and field names are not used for serialization, only ids embedded in generated code. It makes it possible to compile two versions of a model in an application, e.g. by changing the package name of the old one. This helps a lot with data versioning, as it allows continuous operation of a system while a database is updated. More info about this can be found in the Internals chapter, and the Versioning example.

Generated classes also support change notification. .NET classes implement INotifyPropertyChanged, listeners are used on Java/GWT:

    object.addListener(new FieldListener() {
        public void onFieldChanged(int fieldIndex) {
            if (fieldIndex == HelloWorld.TEXT_INDEX)
                System.out.println("Field 'text' has changed");
        }
    });

### <a name="replication">Replication</a>

Replication starts when a transactional object is sent to another process. Here is an example with a transactional map sent from a server to a client. If client code adds a new key/value pair, it is propagated to the server's replica. Code on the server can get notified by registering a listener:

![API](wiki/images/replication.png)

ObjectFabric does not support eventual consistency, every write on a distributed object is ordered by one server. For scalability purposes, objects can be partitioned. Each partition can have a different master. Partitions are called Trunks, by analogy with source control systems (cf. Transactions).

Each process has a default trunk, created on start. By default, objects and transactions created locally are part of it. When a client connects to a server it can set the server's trunk as its new default, so that all objects and transactions created on the client are coordinated by the server.

Objects can reference objects from other trunks, but there is no ordering guaranty between trunks. If a thread writes an object from trunk A and then another from trunk B, change notifications can be raised in the order B then A. Change tracking and notifications in a single trunk are ordered, which is relevant e.g. for accurate logging.

It is possible to create new trunks by calling

    Site.getLocal().createTrunk()

The class Site represents a location for a replica of a distributed object. It usually represents a process. Default settings should work for most applications when creating a trunk. When necessary they can be changed using one of the method overloads. Three arguments are currently functional:

* ConflictDetection defines how conflicts should be detected between transactions.
* Granularity defines if the system is allowed to skip intermediary values and only keep the last one when a field changes rapidly.
* Store defines where data must be stored when an object of this trunk is made persistent.

Please refer to the API reference for detailed descriptions.

### <a name="persistence">Persistence</a>

If a trunk has been created with a store, its objects can be persisted. A store has a root object. Every object referenced by the root also gets stored. Here is an example that stores an object in a file store, then creates a reference from it to store a second object. It is described in more details in the getting started section.

    FileStore store = new FileStore("test.db");
    Transaction trunk = Site.getLocal().createTrunk(store);
    Transaction.setDefaultTrunk(trunk);
    MyClass root = new MyClass();
    store.setRoot(root);
    root.setField(new MyClass());

It is possible to use the classic key/value pair model by setting a lazy map as the root of a store, and retrieving objects one at a time using text keys. Objects have unique identities in the store so they can be part of multiple collections without wasting storage space of performance.

Persistence is continuous, but stores have a flush method to let a thread wait until updates have been persisted. Flush makes sure the underlying back-end has secured the data, e.g. the Java file store calls java.io.FileDescriptor.sync(). Performance is sufficient for many applications to be able to manipulate objects as if they were not persistent.

Several back-ends are supported.

* FileStore has a similar architecture to BerkeleyDB: a BTree and write-ahead log mechanism. Objects are encoded in the same binary format used for replication, so that it is not necessary to define a schema. It allows very high performance, partial object updates, and optionally can keep a history of changes instead of only the last version. 
* Cassandra, same schema-less format and write-ahead log for consistency. Automatically spreads data evenly across Cassandra nodes.
* SQL based, allows simple mapping from an object type to a relational table.

ObjectFabric separates storage and indexing/querying. Most, if not all of an application can often be written by fetching data by key/value using lazy maps. When queries are needed, ObjectFabric provides extensions that can build and maintain an index, based on SQLite or Lucene for full-text search, the basic O/R mapper to do SQL queries, or graph databases.

Indexes are not linked to persistence, they can index in-memory objects, and they do not need to be durable as they can always be rebuilt from a store. Indexes contain the indexed object fields, and an id to allow fetching the full object from memory or a store.

### <a name="transactions">Transactions</a>

Transactions are made possible by a powerful Software Transactional Memory implementation described in the Internals chapter. They help with concurrent programming, error recovery by roll-backing partial updates, performance by allowing speculative execution while waiting for previous acknowledgements, and more. The Java API is the following:

    Transaction.run(new Runnable() {
        public void run() {
            if (object.getFieldA() == 0)
                object.setFieldB(1);
        }
    });

This code ensures that field B is only set if field A is equal to 0. This behavior could be achieved locally e.g., on Java using an AtomicInteger, if the read and write operations were performed on the same field. Using a transaction, any number of reads and write can be performed, and on separate fields.

Transactions are a very important concept across ObjectFabric, replication and persistence and implemented as extensions to the transactional memory. E.g. when a change is performed on a replica, it is wrapped in a transaction, serialized, and committed on the master. If the operation is successful, the transaction is then committed on the caller. Otherwise the caller gets notified of the failure.

Transactions, like replication, are optimistic. They do not acquire locks, but commit can fail if conflicts are detected, and transactions can be retried. If you use the `run` method as in the previous example, the runnable is automatically re-executed.

ObjectFabric is inspired from source control systems, where branches are started from a "trunk". Transactions are children of a root transaction called a trunk. It is used as the abstraction for a partition as described earlier. Objects are also part of a trunk. They can reference objects from another trunk, but have to be updated in different transactions. A transaction cannot span multiple trunks.

### <a name="reference">Reference</a>

The [API Reference](http://objectfabric.com/javadoc) ([zip](http://objectfabric.com/javadoc.zip)) describes the Java version. The GWT version is almost identical. The .NET version is functionally equivalent but uses different conventions. Mainly, it uses properties and events, and asynchronous methods use `Task` instead of callbacks to be compatible with C# and VB `async`.

## <a name="gettingStarted">Getting Started</a>

### <a name="gettingStarted_hello">Hello World</a>

Any self-respecting tutorial starts with a Hello Word. This shows how to send a simple text string between Java, .NET, and Web applications, starting from scratch.

1. Download a [Java JDK](http://www.oracle.com/technetwork/java/javase/downloads/index.html), [Eclipse IDE for Java Developers](http://www.eclipse.org/downloads), and [ObjectFabric](https://github.com/ObjectFabric/ObjectFabric/archives/master)

2. Unzip and import ObjectFabric projects in Eclipse

![Import Projects](wiki/images/import.png)

3. Test the Hello World Java sample
    * In Package Explorer, go to objectfabric.examples/intro/part01/helloworld
    * Launch Server.java (right click -> Debug As -> Java app)
    * Launch Client.java
    * Server console should show Hello World. You're all set to develop Java apps!

4. Test the Hello World .NET sample
    * In construction

5. Test the Hello World Google Web Toolkit sample
    * Follow the GWT plugin [install instructions](http://code.google.com/eclipse/docs/download.html)
    * If you killed the Java server from previous step, launch it again (Server.java)
    * In Package Explorer, go to of4gwt.intro01.helloworld/src/helloworld
    * Launch the Web app (app.gwt.xml -> right click -> Debug As -> Web Application)
    * Server console should again show Hello World. You're all set to write GWT apps!

6. Test the Hello World JavaScript sample
    * In construction

### <a name="gettingStarted_model">Object Model</a>

This example shows some of the types provided by ObjectFabric, and how to define your own. It is similar to Hello Word, but also sends primitives, collections, and objects generated from an XML description.

Class /generator/Main.java shows how to generate Java and C# classes from an object model definition. Here, the Java, GWT and .NET versions share the same UID, so they will be seen as the same by ObjectFabric, and can exchange objects with each other. Class names are ignored by the serialization mechanism, so packages can be changed between platforms, e.g. to conform to conventions.

### <a name="gettingStarted_replication">Replication</a>

This example registers listeners on two transactional objects (MyClass & TSet) in one process (Server), and modifies those objects in another process (Client). Listeners are invoked on the server as notification of the changes made on the client.

Notifications also work the other way, from server to client.

### <a name="gettingStarted_stores">Stores</a>

Shows how to make objects persistent. This particular example uses a file store, and shows how get acknowledgement that data is safely stored on disk, either synchronously, passing a callback or using a Future. Transactions can be used to batch several updates, to maintain data consistency or for performance.

### <a name="gettingStarted_indexes">Indexes</a>

Shows how to index and query objects. This particular example uses SQLite to perform full-text search over objects. In this case, objects are added manually to a store and indexed during the process, and retrieved later using various queries. In other cases, objects can be automatically stored and indexed by some of their fields.

### <a name="gettingStarted_transactions">Transactions</a>

Performs transactions on objects, using either direct calls on a transaction objects, or the `run` static method. Closed inner transactions are supported. The multi-threaded example shows that each thread always sees a consistent view of memory, even as other threads concurrently modify the same objects.

This example is also an overview of trunks, the "root" transaction that ObjectFabric uses as a partitioning abstraction. When creating an object or starting a transaction, it is possible to specify which trunk it will belong to. A trunk can be associated with a store, in which case its objects can be made persistent.

### <a name="gettingStarted_methods">Methods</a>

ObjectFabric allows methods to be defined on transactional objects. Using an XML object definition for example, a method is declared like a class, with a set of arguments, and a return type. The generator produces several overloads, allowing execution on an executor and asynchronous invocation. The implementation should not be written in the generated code to avoid losing it when regenerating the class. Instead on Java you can extends the class as in this example. On C# it is also possible to use partial classes.

If the target object is a replica, methods will by default be executed in the process which created the object. Methods can be invoked across platforms. As a performance remark, arguments and return values are part of the replication infrastructure. If you pass transactional objects already known on both sides, their content does not need to be serialized and ObjectFabric sends only short ids.

### <a name="gettingStarted_tls">TLS</a>

How to create secure socket connections between Java, .NET and Web applications.

### <a name="gettingStarted_versioning">Versioning</a>

This sample shows how to read an object from the store of an old version of an application. Class names are ignored by the serialization mechanism, so an application can contain two versions of a generated object model. The old version is renamed to another package, e.g. myPackage.v1, and the new model is generated. Application code can then use `instanceof` to test if an object read from a store or network is from the new or old version, and convert objects if necessary.

## <a name="samples">Samples</a>

### <a name="images">Images</a>

This sample demonstrates replication by letting the user drag images on the screen, and see images moving in sync on other processes. When you launch Images.java, it starts a server, if you launch more instances, they will connect to the existing server instead and synchronize images positions.

The web application (of4gwt.samples.images/src/images/app.gwt.xml) can also connect to the Java server and supports dragging images.

The architecture is very simple, the server creates a set of images, and share it with clients. When the user clicks the button, and image is added to the set. All processes have registered a listener on the set, so they will react to this and drag the new images on the screen.   

Processes also register listeners on images, so that dragging one will raise listeners on all processes and induce redraw to that the images moves.  

### <a name="chess">Chess</a>

TODO

## <a name="deploy">Deploy on EC2 in one (double) click</a>

ObjectFabric deployment tools are based on Apache Ant, which is a breeze to run from a command line and is built-in if you use Eclipse. Here is how to deploy our previous Hello Word sample server to Amazon EC2:

1. Start an Amazon Linux AMI
   * Click Signup For Amazon EC2 at [http://aws.amazon.com](http://aws.amazon.com)
   * Follow the registration until reaching the [AWS Management Console](https://console.aws.amazon.com/ec2/home#s=Instances)
   * Go to the EC2 tab and click Launch Instance
   * Select an AMI, e.g. Basic 32-bit Amazon Linux AMI
   * Click Continue until reaching Create a new Key Pair, download it
   * Create a new Security Group, type Port range: 8080 and Add Rule
   * Launch
1. Write settings about your EC2 instance to objectfabric.examples/build.xml
   * Set ‘public dns‘ from AWS Management Console bottom panel for your instance
   * Point ‘private key’ to your Key Pair downloaded before

1. Run Ant tasks to build and deploy the sample
   * In Eclipse, go to the Ant window (menu Window -> Show View -> Ant)
   * Drag and drop the build files (objectfabric/build.xml & objectfabric.examples/build.xml)
   * Run (double click) task ‘jar’ in objectfabric to build objectfabric.jar 
   * Run task ‘open command line and debug port’ in objectfabric.examples
      * On first execution, type yes to add the ec2 instance to known_hosts
   * Run task ‘deploy and start’ in objectfabric.examples

![Ant Tasks](wiki/images/deploy.png)

1. Test your server using objectfabric.examples/part01/helloworld/Client.java
   * Change “localhost” to your instance public DNS
   * Launch by right-clicking Client.java in Package Explorer -> Debug As -> Java app

1. You’re all set!
   You can deploy your own server by customizing build.xml from objectfabric.examples

## <a name="internals">Internals</a>

### <a name="stm">Transactional Memory</a>

ObjectFabric is based on the [Software Transactional Memory](http://en.wikipedia.org/wiki/Software_transactional_memory) described in this [paper](wiki/Publications). Transactional memories are an attempt to simplify multithreaded programming and make software more robust. The idea is to use transactions when modifying memory, in the same way it can be done with a database.

#### <a name="handling">Handling Failures</a>

An often overlooked benefit of a TM is that it simplifies the way developers handle failures. Many applications do not even try to restore their data structures to a consistent state when an exception occurs. They either crash immediately, or catch the exception and attempt to continue. If a data structure has been corrupted, the application might exhibit undefined behavior. It can crash randomly later, leaving few hints to developers about the root cause of the problem. It can also corrupt a database or a file.

Hardening an application in this case involves writing compensating code in catch clauses of exceptions to undo incomplete actions, and try to bring back the application to a consistent state. This code can be hard to get right, and is exercised very rarely, which makes it even harder to keep correct as the code base evolves.

When objects are modified using transactions, it is no longer necessary to write compensating code. When an exception occurs, the current transaction can be aborted. Updates are automatically rollbacked, and the application returns to its previous consistent state. This is made possible since transactional memories exhibit the A of the well-known ACID databases properties, i.e., atomicity. A fully transactional application atomically jumps from a consistent state to the next, keeping intermediary values of objects private to each thread. Software can be made more robust with less work.
Transactional memories also exhibit the I in ACID, for isolation, which means several transactions can run isolated from each other in a multithreaded application.

#### <a name="concurrent">Concurrent Programming</a>

The main benefit of a TM, particularly today since processors are made of more and more cores, is to simplify concurrency. Instead of using locks to serialize access to objects, updates are done in the context of transactions. Current STMs show higher performance overheads than locking, but remove a lot of the complexity of the later. They allow developers to ignore issues like lock ordering to avoid deadlocks, or having to analyze internal locking scheme of components to deal with non-composability. Non-composability means that two components which are correctly protected by locks when used separately can exhibit incorrect behaviors when used together.

There are many TM implementations, with various semantics, sometimes exposing developers to surprising pitfalls. ObjectFabric is designed to be as easy and safe as possible. A transactional object is a kind of superset of a regular object, it behaves the same way in the absence of a transaction. Starting a transaction allows a thread to run in isolation, and to commit multiple changes atomically. ObjectFabric uses Multi Version Concurrency Control in a way that achieves the highest level of transaction isolation, view serializable, which is similar to the semantic of source control systems.

* A transaction takes a full snapshot of the world when it starts, like a developer takes a snapshot of a project by checking it out. A transaction reads values as they were when it started, it never sees inconsistent data.
* A transaction never aborts in-flight. A transaction can run as long as needed, without preventing other thread from making progress or committing. If there was a conflict, it will be detected only at the end, and the commit will fail.
* Global progress is guaranteed. When a transaction conflicts with another one, it can be retried. This can only happen if the other one successfully committed first, and our implementation is lock free, which together guarantees no deadlock or livelock can occur in your application. Starvation is still possible for a long transaction, if it is continuously aborted by short ones.

Here is a schema of two threads taking snapshots, running in isolation, and merging their changes at the end.

![Transactions](wiki/images/transactions.png)

#### <a name="performance">Performance</a>

By default, if a transaction is not running, every read and write to a transactional object creates and commits a transaction. This is done by the code generated in each getter and setter. When performing several reads or writes in a row, it is preferable to start a transaction and do all operations in its context. This way, only one transaction is committed. This can be done automatically by overriding AutoCommitPolicy, as shown e.g., by SwingConfig. This class is used for Swing applications and let the UI thread do several changes on a transaction before doing a commit.

Performance overhead for ObjectFabric occurs mainly during transaction commit. Best performance will therefore be achieved with longer transactions, to amortize the cost of each commit with more transactional operations. The following micro benchmark compares the performance of our transactional map to java.util.concurrent.ConcurrentHashMap, the state of the art concurrent map provided by the Java platform.

We used a dual 4 cores Xeon at 2.5 GHz, for a total of 8 cores. This processor does not use simultaneous multithreading, so the number of software threads has been set to 8. Keys and values stored in maps are simple integers. For each run, we measure the number of reads (get(key)) and writes (put(key, value)) to the map per second. The first run (Figure 1) varies write ratio between 0% (only reads) to 100% (only writes), and transaction length between 1 and 1000 operations. As expected, performance for small transactions is not competitive, between 150,000 (100% writes) and 1.5 million operations per second (0% writes), compared to a worst case of 12.5 million (100% writes) for ConcurrentHashMap. When transactions get longer, more reads and writes are performed by transaction and amortize the cost of each commit. Performance then gets better than ConcurrentHashMap, in particular for high write ratios as ConcurrentHashMap needs to acquire a lock for each write.

![Performance](wiki/images/perf1.png)

The second run (Figure 2) varies transaction length and conflict probability between transactions. Instead of either reading or writing a value, transactions always read and write each key. If two transactions access the same key, then one of them will detect an invalid read, abort and be retried. Probability of conflict is adjusted by generating a different number of keys, from one key per operation (0% conflict) to one key for the whole benchmark (100% conflicts). For ConcurrentHashMap, more threads accessing the same keys create more contention on write locks and lower performance, as visible on the graph.

![Performance](wiki/images/perf2.png)

Here again, performance exceeds that of the non-transactional map, but only for long transactions. In the worst case, with one key per benchmark, transactional logs show a very high retry count, around 3.5 times the number of transactions, and relatively independent from transaction length. This result seems intuitive for 8 concurrent transactions of same length: one of them will commit first, the second one will retry once, the third two times etc. for an approximate retry count of 1 + 2 + 3 + 4 + 5 + 6 + 7 = 28 = 3.5 * 8.

### <a name="extensions">Extensions</a>

ObjectFabric provides an API for extensions to register and interact with the transactional memory. Extensions can intercept transactions before they commit, or be notified after a commit. Logger is an extension which writes textual descriptions of commits after they occur. Extensions have access to the target transactional object, previous and current values, and initiating connection in a distributed setting, which can have the authenticated user. It allows Logger to create detailed descriptions like "User Joe changed Amount on Order from 4 to 5 from IP x.x.x.x at 4:30 PM".

Replication is implemented as an extension. It intercepts transactions before or after commit, depending on if the machine if a client or master for this trunk. Transactions are serialized over the network, committed remotely, and acknowledgements are sent for clients. As objects on both machines are modified by equivalent transactions, they stay synchronized.

![Replication](wiki/images/replication2.png)

Objects maintain a unique identity in each process, so if two replicas reference the same one, three objects will be created remotely. Clients contain a subset of their server's object graph, and replication stops for an object when it gets garbage collected on the client. Objects are saved from garbage collection on the server as long as a client has a replica to maintain replication.

![Replication](wiki/images/replication3.png)

Persistence work the same way, by intercepting and serializing transactions to a store. If the write is successful, the transaction is acknowledged. Threads can keep writing to objects while a commit is pending, the store can batch a set of pending transactions and persist them at once for better performance, in particular for high latency back-ends. The store can either write a complete history of each transactional object, by writing every version, or store only its last value like a regular database.

The extension mechanism can be used to add any kind of behavior to transactions, and we welcome users to experiment with their own. For example, persistence introduced the D in ACID, for durability. We are now working on an extension to achieve the C for consistency, by enforcing constraints or rules on transactional objects in addition to the type system. Constraints would be evaluated before transaction commit, like persistence. If a constraint is violated, the commit would fails. To carry on the source-control analogy, it would be like a developer running tests to ensure the code is still in a valid state before committing changes.

## <a name="status">Development Status</a>

TODO
