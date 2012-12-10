* <a href="wiki/Home#wiki-concepts">Concepts</a>
* <a href="wiki/Home#wiki-internals">Internals</a>
* <a href="wiki/Implementations">Implementations</a>

#<a name="concepts">Concepts</a>

Please first check [objectfabric.org](http://objectfabric.org) for an overview.

####Resource Versioning

ObjectFabric's main proposition is to add versioning to resources, by keeping track of each change in an append-only way, instead of updating resources in-place.

The Good

* Data is never sent twice, only deltas compared to previous versions.
* The store becomes the log, as every change is recorded. Source control systems get it right.
* Compatible with existing infrastructure, unlike versioning methods like [HTTP PATCH](http://tools.ietf.org/html/rfc5789) which requires special server support.
* Caches do not need expiration policies. Data is immutable and can be kept as long as there is space. Our implementation optionally figures out when a version is not reachable anymore and deletes it.
* Automatic idempotency. Instead of making a request/response to a server, e.g. to create an item, creating it locally and letting the change replicate guaranties it will only be created once. The local action always succeeds, and the system can figure if a change has already been replicated.

The Bad

* Applications must be able to get the list of changes for a resource. E.g. by listing files in a folder if loading locally, using WebDAV, a custom servlet etc. Our implementation sends change sets using a basic binary protocol over WebSocket.
* Clients must merge changes to get the actual resource representation. E.g. using tools for JSON Patch. Our implementation uses a STM, as described below.
* Changes must be merged by clients in the right order. This could be done using timestamps, but to be usable e.g. on the Web, where machines might not have accurate clocks, OF adds vector clock information to each change. The algorithm is derived from NoSQL stores.

The Ugly

* Not found yet, crossing fingers.

####Data Model

The system can do a better job at synchronization if it has some understanding of an application's data. For this reason ObjectFabric provides abstractions like collections, arrays and counters. It exposes them using a convenient type for each platform, e.g. a java.util.Set on the JVM.

#<a name="internals">Internals</a>

####Ordering

One difficulty is to order versions when merging them. Our vector-clock system uses a UID per client, which is cached with resources, e.g. using IndexedDB on browsers. When a resource is modified, the client increments a counter and adds it with its UID to the change description. It also adds UIDs and associated counters of all other known writers of this resource. When another process receives the change, it can insert it at the right position relative to the ones already loaded, and determine what data to keep or to discard during merge.

This allows changes to propagate in any order through the cloud, or to be stored by offline clients for some time, and still be merged correctly. When the vector clock determines that changes have been made concurrently, there might be conflicts. The current policy is to choose the change with the highest UID, which is deterministic, for eventual consistency. In some cases the right way would be to expose conflicts to the user to pick a version.

Resource versions are currently represented using a binary protocol for efficiency and because OF is present on both ends. For storage and interoperability they could also be written e.g. as [JSON Patch](http://tools.ietf.org/html/draft-ietf-appsawg-json-patch-03).

####Tracking and Merging Changes

OF uses a [Software Transactional Memory](http://en.wikipedia.org/wiki/Software_transactional_memory). Updates to objects get added to a transaction write set, which is then serialized to form a new resource version. When receiving a version, it is deserialized into a new transaction, and applied by committing it.

This allows very high performance and a clean semantic, like source control systems, where multiple changes can be committed atomically. On the receiving end, objects also seem to update atomically, which avoids all kinds of problems with thread coordination and error recovery. Our implementation is based on an older project called XSTM described [here](https://dl.acm.org/authorize?376996). 