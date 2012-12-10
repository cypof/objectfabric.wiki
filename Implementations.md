* <a href="wiki/Home#wiki-api">Shared</a>
* <a href="wiki/Home#wiki-jvm">JVM, GWT and Android</a>
* <a href="wiki/Home#wiki-js">JavaScript</a>
* <a href="wiki/Home#wiki-clr">.NET</a>

#<a name="shared">Shared</a>

[API](http://objectfabric.org/api/index.html)

ObjectFabric main classes are [Resource](http://objectfabric.org/api/index.html?org/objectfabric/Resource.html), [Workspace](http://objectfabric.org/api/index.html?org/objectfabric/Workspace.html), and [Location](http://objectfabric.org/api/index.html?org/objectfabric/Location.html), which are mostly the same for all platforms. Please follow the links for more info.

ObjectFabric is primarily written as a Java library. It is symmetric between clients and servers, lightweight, and does not have dependencies, so that it can be recompiled to other platforms. [Google Web Toolkit](http://code.google.com/webtoolkit) exports it to JavaScript apps on browsers and Node.js, and [IKVM](http://www.ikvm.net) to .NET and Mono.

All implementations allow resources to contain primitives like strings, collections like maps, arrays, and counters. They use their platform's conventions for base types, naming, callbacks etc, and can interoperate with any of the others.

Road Map

* Expose synchronization conflicts for user resolution.
* Support iOS using maybe J2ObjC or MonoTouch

#<a name="jvm">JVM, GWT and Android</a>

* Supports primitive types listed in [Immutable](https://github.com/objectfabric/objectfabric/blob/master/objectfabric/api/src/main/java/org/objectfabric/Immutable.java).
* Collections are exposed as java.util.Set, java.util.Map and generated array equivalents.
* Custom objects can be defined through code generation for more complex data models.
* Resources can be stored in SQLite, IndexedDB or file system.
* Simple API for other stores and data formats.
* Server using [Netty](https://netty.io).

Non-immutable types have listeners for change notification, e.g. for a map

    map.addListener(new AbstractKeyListener() {
        // A key has been put in the map
        public void onPut(Object key) {
            Object newValue = map.get(key);
        }
    }

Maven

    <dependency>
      <groupId>org.objectfabric</groupId>
      <artifactId>objectfabric</artifactId>
      <version>0.9.1</version>
    </dependency>

Samples

* [master](https://github.com/objectfabric/objectfabric/tree/master/objectfabric.examples/java/src/main/java)
* [zip](https://github.com/objectfabric/objectfabric/archive/v0.9.1-samples.zip) (points to latest release, use this one to get dependencies resolved by Maven, e.g. in Eclipse: File -> Import -> Maven -> Existing Maven Projects -> objectfabric.examples. Should be all set.)

Road Map

* Packaging as a servlet
* Basic clustering support (alpha)

#<a name="js">JavaScript</a>

* Primitives are mapped to JS by [gwt-exporter](http://code.google.com/p/gwt-exporter). We only test strings and ints.
* Collections are mapped to custom objects, check [sample](https://github.com/objectfabric/objectfabric/blob/master/objectfabric.examples/js/src/main/webapp/05objectmodel.html) for usage.
* Caching and off-line support using IndexedDB.
* Server using Node.js.

Non-immutable types have callbacks for change notification, e.g. for a map

    map.onput(function(key) {
      var newValue = map.get(key);
    });

Samples

[objectfabric-js.zip](https://github.com/downloads/objectfabric/objectfabric/objectfabric-js.zip)

Road Map

* Comet fallback for old browsers

#<a name="clr">.NET</a>

* Supports primitive types listed in [Immutable](https://github.com/objectfabric/objectfabric/blob/master/objectfabric/api/src/main/java/org/objectfabric/Immutable.java).
* Collections are mapped to IDictionary, ISet and a generic array equivalent.
* Custom objects can be defined through code generation for more complex data models.
* Data binding (objects implement INotifyPropertyChanged and INotifyCollectionChanged)

Non-immutable types have events for change notification, e.g. for a map

    dictionary.Added += key =>
    {
        object newValue = dictionary[key]);
    };

Road Map

* Offline support using SQLite
* Server using .NET 4.5 WebSockets
* WinRT support