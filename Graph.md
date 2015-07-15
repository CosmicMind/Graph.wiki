### Manages Nodes in the persistent layer, as well as, offers watchers to monitor

```swift
private struct GraphPersistentStoreCoordinator
```
### init

```swift
override public init()
```
### deinit

```swift
deinit
```
### save

```swift
public func save()
```
### save

```swift
public func save(completion: ((success: Bool, error: NSError?) -> ())?)
```
### watch(Entity)

```swift
public func watch(Entity type: String!)
```
### watch(EntityGroup)

```swift
public func watch(EntityGroup name: String!)
```
### watch(EntityProperty)

```swift
public func watch(EntityProperty name: String!)
```
### watch(Action)

```swift
public func watch(Action type: String!)
```
### watch(ActionGroup)

```swift
public func watch(ActionGroup name: String!)
```
### watch(ActionProperty)

```swift
public func watch(ActionProperty name: String!)
```
### watch(Bond)

```swift
public func watch(Bond type: String!)
```
### watch(BondGroup)

```swift
public func watch(BondGroup name: String!)
```
### watch(BondProperty)

```swift
public func watch(BondProperty name: String!)
```
### search(Entity)

```swift
public func search(Entity type: String) -> Tree<String, Entity>
```
### search(EntityGroup)

```swift
public func search(EntityGroup name: String) -> MultiTree<String, Entity>
```
### search(EntityGroupMap)

```swift
public func search(EntityGroupMap name: String) -> Tree<String, MultiTree<String, Entity>>
```
### search(EntityProperty)

```swift
public func search(EntityProperty name: String) -> MultiTree<String, Entity>
```
### search(EntityProperty)

```swift
public func search(EntityProperty name: String, value: String) -> MultiTree<String, Entity>
```
### search(EntityProperty)

```swift
public func search(EntityProperty name: String, value: Int) -> MultiTree<String, Entity>
```
### search(Action)

```swift
public func search(Action type: String) -> Tree<String, Action>
```
### search(ActionGroup)

```swift
public func search(ActionGroup name: String) -> MultiTree<String, Action>
```
### search(ActionGroupMap)

```swift
public func search(ActionGroupMap name: String) -> Tree<String, MultiTree<String, Action>>
```
### search(ActionProperty)

```swift
public func search(ActionProperty name: String) -> MultiTree<String, Action>
```
### search(ActionProperty)

```swift
public func search(ActionProperty name: String, value: String) -> MultiTree<String, Action>
```
### search(ActionProperty)

```swift
public func search(ActionProperty name: String, value: Int) -> MultiTree<String, Action>
```
### search(Bond)

```swift
public func search(Bond type: String) -> Tree<String, Bond>
```
### search(BondGroup)

```swift
public func search(BondGroup name: String) -> MultiTree<String, Bond>
```
### search(BondGroupMap)

```swift
public func search(BondGroupMap name: String) -> Tree<String, MultiTree<String, Bond>>
```
### search(BondProperty)

```swift
public func search(BondProperty name: String) -> MultiTree<String, Bond>
```
### search(BondProperty)

```swift
public func search(BondProperty name: String, value: String) -> MultiTree<String, Bond>
```
### search(BondProperty)

```swift
public func search(BondProperty name: String, value: Int) -> MultiTree<String, Bond>
```
### managedObjectContextDidSave

```swift
public func managedObjectContextDidSave(notification: NSNotification)
```
### worker

```swift
internal var worker: NSManagedObjectContext?
```
### prepareForObservation

```swift
private func prepareForObservation()
```
### addPredicateToContextWatcher

```swift
private func addPredicateToContextWatcher(entityDescription: NSEntityDescription!, predicate: NSPredicate!)
```
### ensureWatching

```swift
private func ensureWatching(key: String!, index: String!) -> Bool
```
### addWatcher

```swift
internal func addWatcher(key: String!, value: String!, index: String!, entityDescriptionName: String!, managedObjectClassName: String!)
```
### search

```swift
private func search(entityDescriptorName: NSString!, predicate: NSPredicate!) -> Array<AnyObject>!
```
### search

```swift
private func search(entityDescriptorName: NSString!, predicate: NSPredicate!, sort: Array<NSSortDescriptor>?) -> Array<AnyObject>!
```
