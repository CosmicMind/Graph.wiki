### init
Initializer for the Object. 
```swift
override public init()
```
### deinit
Deinitializes the Object, mainly removing itself as an observer for NSNotifications. 
```swift
deinit
```
### save
Updates the persistent layer by processing all the changes in the Graph. 
```swift
public func save()
```
### save
Updates the persistent layer by processing all the changes in the Graph. 
```swift
public func save(completion: ((success: Bool, error: NSError?) -> ())?)
```
### watch(Entity)
Attaches the Graph instance to NotificationCenter in order to observe changes for an Entity with the spcified type. 
```swift
public func watch(Entity type: String!)
```
### watch(EntityGroup)
Attaches the Graph instance to NotificationCenter in order to observe changes for an Entity with the specified group name. 
```swift
public func watch(EntityGroup name: String!)
```
### watch(EntityProperty)
Attaches the Graph instance to NotificationCenter in order to observe changes for an Entity with the specified property name. 
```swift
public func watch(EntityProperty name: String!)
```
### watch(Action)
Attaches the Graph instance to NotificationCenter in order to Observe changes for an Action with the spcified type. 
```swift
public func watch(Action type: String!)
```
### watch(ActionGroup)
Attaches the Graph instance to NotificationCenter in order to observe changes for an Action with the specified group name. 
```swift
public func watch(ActionGroup name: String!)
```
### watch(ActionProperty)
Attaches the Graph instance to NotificationCenter in order to observe changes for an Action with the specified property name. 
```swift
public func watch(ActionProperty name: String!)
```
### watch(Bond)
Attaches the Graph instance to NotificationCenter in order to Observe changes for an Bond with the spcified type. 
```swift
public func watch(Bond type: String!)
```
### watch(BondGroup)
Attaches the Graph instance to NotificationCenter in order to observe changes for an Bond with the specified group name. 
```swift
public func watch(BondGroup name: String!)
```
### watch(BondProperty)
Attaches the Graph instance to NotificationCenter in order to observe changes for an Bond with the specified property name. 
```swift
public func watch(BondProperty name: String!)
```
### search(Entity)
Searches the Graph for Entity Objects with the following type LIKE ?. 
```swift
public func search(Entity type: String) -> OrderedDictionary<String, Entity>
```
### search(EntityGroup)
Searches the Graph for Entity Group Objects with the following name LIKE ?. 
```swift
public func search(EntityGroup name: String) -> OrderedMultiDictionary<String, Entity>
```
### search(EntityGroupMap)
Retrieves all the unique Group Names for Entity Nodes with their Entity Objects. 
```swift
public func search(EntityGroupMap name: String) -> OrderedDictionary<String, OrderedMultiDictionary<String, Entity>>
```
### search(EntityProperty)
Searches the Graph for Entity Property Objects with the following name LIKE ?. 
```swift
public func search(EntityProperty name: String) -> OrderedMultiDictionary<String, Entity>
```
### search(EntityProperty)
Searches the Graph for Entity Property Objects with the following name == ? and value == ?. 
```swift
public func search(EntityProperty name: String, value: String) -> OrderedMultiDictionary<String, Entity>
```
### search(EntityProperty)
Searches the Graph for Entity Property Objects with the following name == ? and value == ?. 
```swift
public func search(EntityProperty name: String, value: Int) -> OrderedMultiDictionary<String, Entity>
```
### search(Action)
Searches the Graph for Action Objects with the following type LIKE ?. 
```swift
public func search(Action type: String) -> OrderedDictionary<String, Action>
```
### search(ActionGroup)
Searches the Graph for Action Group Objects with the following name LIKE ?. 
```swift
public func search(ActionGroup name: String) -> OrderedMultiDictionary<String, Action>
```
### search(ActionGroupMap)
Retrieves all the unique Group Names for Action Nodes with their Action Objects. 
```swift
public func search(ActionGroupMap name: String) -> OrderedDictionary<String, OrderedMultiDictionary<String, Action>>
```
### search(ActionProperty)
Searches the Graph for Action Property Objects with the following name LIKE ?. 
```swift
public func search(ActionProperty name: String) -> OrderedMultiDictionary<String, Action>
```
### search(ActionProperty)
Searches the Graph for Action Property Objects with the following name == ? and value == ?. 
```swift
public func search(ActionProperty name: String, value: String) -> OrderedMultiDictionary<String, Action>
```
### search(ActionProperty)
Searches the Graph for Action Property Objects with the following name == ? and value == ?. 
```swift
public func search(ActionProperty name: String, value: Int) -> OrderedMultiDictionary<String, Action>
```
### search(Bond)
Searches the Graph for Bond Objects with the following type LIKE ?. 
```swift
public func search(Bond type: String) -> OrderedDictionary<String, Bond>
```
### search(BondGroup)
Searches the Graph for Bond Group Objects with the following name LIKE ?. 
```swift
public func search(BondGroup name: String) -> OrderedMultiDictionary<String, Bond>
```
### search(BondGroupMap)
Retrieves all the unique Group Names for Bond Nodes with their Bond Objects. 
```swift
public func search(BondGroupMap name: String) -> OrderedDictionary<String, OrderedMultiDictionary<String, Bond>>
```
### search(BondProperty)
Searches the Graph for Bond Property Objects with the following name LIKE ?. 
```swift
public func search(BondProperty name: String) -> OrderedMultiDictionary<String, Bond>
```
### search(BondProperty)
Searches the Graph for Bond Property Objects with the following name == ? and value == ?. 
```swift
public func search(BondProperty name: String, value: String) -> OrderedMultiDictionary<String, Bond>
```
### search(BondProperty)
Searches the Graph for Bond Property Objects with the following name == ? and value == ?. 
```swift
public func search(BondProperty name: String, value: Int) -> OrderedMultiDictionary<String, Bond>
```
### managedObjectContextDidSave
The callback that NotificationCenter uses when changes occur in the Graph. 
```swift
public func managedObjectContextDidSave(notification: NSNotification)
```
### worker
A NSManagedObjectContext that is configured to be thread safe  for the NSManagedObjects calling on it. 
```swift
internal var worker: NSManagedObjectContext?
```
### prepareForObservation
Ensures NotificationCenter is watching the callback selector for this Graph. 
```swift
private func prepareForObservation()
```
### addPredicateToContextWatcher
Adds the given predicate to the master predicate, which holds all watchers for the Graph. 
```swift
private func addPredicateToContextWatcher(entityDescription: NSEntityDescription!, predicate: NSPredicate!)
```
### ensureWatching
A sanity check if the Graph is already watching the specified index and key. 
```swift
private func ensureWatching(key: String!, index: String!) -> Bool
```
### addWatcher
Adds a watcher to the Graph. 
```swift
internal func addWatcher(key: String!, value: String!, index: String!, entityDescriptionName: String!, managedObjectClassName: String!)
```
### search
Executes a search through CoreData. 
```swift
private func search(entityDescriptorName: NSString!, predicate: NSPredicate!) -> Array<AnyObject>!
```
### search
Executes a search through CoreData. 
```swift
private func search(entityDescriptorName: NSString!, predicate: NSPredicate!, sort: Array<NSSortDescriptor>?) -> Array<AnyObject>!
```
