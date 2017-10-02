Graph is a growing project and will encounter changes throughout its development. It is recommended that the Changelog be reviewed prior to updating versions.

## 2.2.0

* Updated to `Swift 4.0`.

## 2.1.5

* [pr-131](https://github.com/CosmicMind/Graph/pull/131): Merged PR-131, which allows for Package Manager to be used with Graph.

## 2.1.4

* [issue-130](https://github.com/CosmicMind/Graph/issues/130): Updated README with correct sample links. 

## 2.1.3

* Updated for Xcode 8.3.

## 2.1.2

* [issue-123](https://github.com/CosmicMind/Graph/issues/123): Removed unused `Result` enum type that was conflicting with `Alamofire`. 

## 2.1.1

* Updated tests to reflect latest changes in the general Graph API. 

## 2.1.0

* Moved iCloud related delegation methods from `WatchCloudDelegate` to `GraphDelegate`. More documentation can be found here with [Harness Apple's iCloud with Graph](http://cosmicmind.com/graph/icloud).  

## 2.0.6 

* Watch defaults to a running state without needing to call the `Watch.resume` command.

## 2.0.5

* Reworked how `Relationship`'s `subject` and `object` are deleted when deleting an `Entity`. 
* Added additional helpers for searching `Relationships` and `Actions`. 

## 2.0.4

* Fixed issue where `Entity.relationships` and `Entity.actions` would potentially return an `Array` that has not been constructed.

## 2.0.3 

* Updated the `Relationship` and `Action` API to return unique `subjects` and `objects` when using the `Array` search facility, [issue-119](https://github.com/CosmicMind/Graph/issues/119).

## 2.0.2

* Updated `Relationship` API to return `subjects` and `objects` within a `Relationship` Array.
* Added sample [CardTableView](https://github.com/CosmicMind/Samples/tree/master/Graph/CardTableView).

## 2.0.1

We moved all sample projects to a separate repo named [Samples](https://github.com/CosmicMind/Samples) to allow their development to be independent of the Material framework. There has been instances where we needed to update the versions of the framework to accommodate changes that only occurred in the sample projects. 

## 2.0.0

* Complete rework.

## 1.2.3

* Updated the notification handling for multi-graph instances.

## 1.2.2

* Improvements to iCloud support. 
* Updates to internals for better stability. 

## 1.2.1

* Added `fromCloud` boolean to `GraphDelegate` methods to allow the developer to know whether the update came from iCloud or local changes. 

## 1.2.0

* Added iCloud support. 
* Added multi `Graph` support for both iCloud and local storage.
* Updated internals to handle threading better.
* Added `-com.apple.CoreData.ConcurrencyDebug 1` flag to track all threading issues, currently none.

## 1.1.1

* Updated documentation for `Entity`, `Relationship`, and `Action`.

## 1.1.0

* Updated `addGroup` to `addToGroup` for `Entity`, `Relationship`, and `Action`.
* Updated `removeGroup` to `removeFromGroup` for `Entity`, `Relationship`, and `Action`.
* Updated `hasGroup` to `memberOfGroup` for `Entity`, `Relationship`, and `Action`.

## 1.0.13

* Updated documentation for Entities, found [here](http://www.cosmicmind.io/graph/entity).

## 1.0.12

* Added support to store external binary data for property values.

## 1.0.11

* Removed c-style code.

## 1.0.10

* Updated GraphObject to GraphNode to better resemble the GraphJS naming conventions.

## 1.0.9

* Removed c-style ```for``` loops.

## 1.0.8

* Added the ability to adjust the storage type, location, and name for Graph.
* Updated the File class to take in an NSURL when creating new directories.

## 1.0.7

* Disabled test coverage flag by default.

## 1.0.6

* Eliminated Graph instantiation when seeking NSManagedObjectContext references.
* Added required attribute to init methods to allow template and subclassing. 

## 1.0.5

* Added Graph.clear method to clear the datastore. 

## 1.0.4

* Updated Graph async save to call delegation method on main thread to handle UI updates within delegation method calls. 

## 1.0.3

* Updated PodSpec.

## 1.0.2

* Updated minimum target for iOS.

## 1.0.1

* Updated README.

## 1.0.0

* Initial Release.