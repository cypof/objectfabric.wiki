Please first check [objectfabric.org](http://objectfabric.org) for an overview.

* <a href="wiki/Home#wiki-concepts">Concepts</a>
* <a href="wiki/Home#wiki-gettingstarted">Getting Started</a>
* <a href="wiki/Home#wiki-implementations">Implementations</a>
* <a href="wiki/Home#wiki-internals">Internals</a>

#<a name="concepts">Concepts</a>

####Synchronization

ObjectFabric's main proposition is to replace messages and request/response pairs with data synchronization. An application can still be written with a traditional REST architecture, but to truly benefit from the new model it needs a slight design change. Google Docs is a good analogy. Instead of getting and posting document versions, users get the document once and let changes synchronize.

This model is familiar for databases, but might be unusual for other types of applications. E.g. our Chat sample does not send each user's messages directly to the server. Instead, it gets the set of messages corresponding to the chat room, and adds messages to it. This is a trivial change as a developer, but gets you a lot of value: message caching, automatic reconnections without double or lost messages, scalability and high availability as data also synchronizes between servers (clustering support is still alpha).

The system can do a better job at synchronization if it has some understanding of an application's data. For this reason ObjectFabric provides abstractions like collections, arrays and counters. E.g. instead of getting a set of strings as one monolithic JSON text, a client can get it as an ObjectFabric set. It will be exposed as a more convenient type, e.g. a java.util.Set on the JVM, and only changes (deltas) will be transferred later on.

####API

[JavaDoc](http://objectfabric.org/api/index.html)

ObjectFabric main classes are [Resource](http://objectfabric.org/api/index.html?org/objectfabric/Resource.html), [Workspace](http://objectfabric.org/api/index.html?org/objectfabric/Workspace.html), and [Location](http://objectfabric.org/api/index.html?org/objectfabric/Location.html). Please follow the links for more info.

#<a name="gettingstarted">Getting Started</a>

The easiest way is to check the samples. The most complete set is for Java and covers all aspects of this project, some of them are available for Web apps and C#.

####Samples

* [Java](https://github.com/objectfabric/objectfabric/tree/master/objectfabric.examples/java/src/main/java)
* Web: [JavaScript](https://github.com/objectfabric/objectfabric/tree/master/objectfabric.examples/js/src/main/webapp), [GWT](https://github.com/objectfabric/objectfabric/tree/master/objectfabric.examples)
* [C#](https://github.com/objectfabric/objectfabric/tree/master/objectfabric.examples/csharp)

####Packages

<b>Zip</b> (JavaScript)

[objectfabric-js.zip](https://github.com/downloads/objectfabric/objectfabric/objectfabric-js.zip)

<b>Maven</b> (JVM, GWT, Android)

`      <dependency>`<br>
`            <groupId>org.objectfabric</groupId>`<br>
`            <artifactId>objectfabric</artifactId>`<br>
`            <version>0.9.1</version>`<br>
`      </dependency>`<br>

<b>Nuget</b> (.NET)

[nuget.org/packages/ObjectFabric](http://nuget.org/packages/ObjectFabric)

#<a name="implementations">Implementations</a>

ObjectFabric is primarily a Java library. It is symmetric between clients and servers and does not have dependencies, so that it can be recompiled to other platforms. [Google Web Toolkit](http://code.google.com/webtoolkit) compiles it to JavaScript so it can run in-browser, and [IKVM](http://www.ikvm.net) to .NET and Mono. We are looking at options for iOS.

ObjectFabric has an API for extensions. All platform-specific code is written as extensions, in particular networking and offline storage, e.g. WebSocket and IndexedDB in browsers, Netty and SQLite on the JVM.

####Shared

All implementations support the main classes like Resource or Workspace, and allow resource values to be primitives like strings or integers, or collections like maps and sets. Each platform uses its conventions for base types, naming, callbacks etc.

Road Map

* Expose synchronization conflicts, currently one version is picked arbitrarily.
* Support iOS using maybe J2ObjC or MonoTouch

####JVM, GWT and Android

* Supports all primitive types, c.f. [Immutable](https://github.com/objectfabric/objectfabric/blob/master/objectfabric/api/src/main/java/org/objectfabric/Immutable.java) for the list.
* java.util.Set, java.util.Map, typed arrays generated for each primitive type, and counters.
* Custom objects can be defined through code generation for more complex data models.
* WebSockets. On the JVM, sockets and standalone servers using [Netty](https://netty.io)
* Resources can be stored in IndexedDB, file system and [SQLite](http://www.sqlite.org)

Non-immutable types have listeners for change notification, e.g. for a map

    map.addListener(new AbstractKeyListener() {
        // A key has been put in the map
        public void onPut(Object key) {
            Object newValue = map.get(key);
        }
    }

Road Map

* Packaging as a Tomcat servlet (alpha)
* Clustering support (alpha)

####JavaScript

* Primitives are supported through [gwt-exporter](http://code.google.com/p/gwt-exporter). We only tested Strings and ints.
* Maps, sets and arrays are custom objects, check the [sample](https://github.com/objectfabric/objectfabric/blob/master/objectfabric.examples/js/src/main/webapp/05objectmodel.html) for usage.
* Caching and off-line support using IndexedDB.
* WebSocket

Non-immutable types have callbacks, e.g. for a map

    map.onput(function(key) {
      var newValue = map.get(key);
    });

Road Map

* Comet fallback for old browsers
* Server implementation over node.js

####CLR

* All primitive types
* ISet, IDictionary, and generic equivalent of arrays
* WebSockets
* Custom objects can be defined through code generation for more complex data models.
* Data binding (objects implement INotifyPropertyChanged and INotifyCollectionChanged)

Events, e.g. for a map

    dictionary.Added += (key) =>
    {
        object newValue = dictionary[key]);
    };

Road Map

* Offline support using SQLite
* Server implementation
* WinRT support

#<a name="internals">Internals</a>

####Resource Versioning

Web protocols do not currently have versioning support. [HTTP PATCH](http://tools.ietf.org/html/rfc5789) is a step in the right direction, but requires upgrading existing Web infrastructure. Other efforts like [WebDAV Versioning](http://www.webdav.org/deltav/protocol/draft-ietf-webdav-versioning-xx.7.htm) have the same constraints, they require special support from servers.

ObjectFabric is trying the other approach of splitting resources into multiple versions, each of which is a regular immutable resource that can be transferred using existing protocols. Loading an ObjectFabric resource amounts to listing all versions at a given URI, getting the ones not already known by the client, and merging them client side.

Resource versions can be served by today's Web servers, but using ObjectFabric also server side adds performance, as clients can then use a protocol specialized for real-time transfer of versions.

####Ordering

The difficulty with this approach is to order versions when merging them. ObjectFabric uses a vector-clock system similar to the ones used by NoSQL stores. When a resource is modified, a new version is created containing a representation of the delta (e.g. a new element in a set), the list of versions currently loaded in the client (dependencies), and known vector-clocks (happened-before relationships). When another process receives this version, it can insert it at the right position relative to the ones it already knows, and determine what data to keep or to discard during merge.

Resource versions are currently represented using a binary protocol for efficiency and because there is no other implementation to interoperate with yet, but could also be written e.g. as [JSON Patch](http://tools.ietf.org/html/draft-ietf-appsawg-json-patch-03).

####Tracking and Applying Changes

ObjectFabric tracks and apply changes using a [Software Transactional Memory](http://en.wikipedia.org/wiki/Software_transactional_memory). Updates to objects get added to a transaction write set, which is then serialized to form a new resource version. When receiving a version, it is deserialized into a new transaction, and applied by committing it.

This allows very high performance and a clean semantic, like source control systems, where multiple changes can be committed atomically. On the receiving end, objects also seem to update atomically, which avoids all kinds of problems with thread coordination and error recovery. Our implementation is based on an older project called XSTM described [here](https://dl.acm.org/authorize?376996).
