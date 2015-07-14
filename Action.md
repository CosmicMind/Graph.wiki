### Overview
Represents Action Nodes, which are repetitive relationships between Entity Nodes.
```swift
public class Action: NSObject
```
### init
Initializes Action with a given ManagedAction.
```swift
internal let node: ManagedAction
```
### init
An initializer for the wrapped Model Object with a given type.
```swift
public convenience init(type: String)
```
### nodeClass
Retrieves the nodeClass for the Model Object that is wrapped internally.
```swift
public var nodeClass: String
```
### type
Retrieves the type for the Model Object that is wrapped internally.
```swift
public var type: String
```
### id
Retrieves the ID for the Model Object that is wrapped internally.
```swift
public var id: String
```
### createdDate
Retrieves the date the Model Object was created.
```swift
public var createdDate: NSDate
```
### properties
Allows for Dictionary style coding, which maps to the wrapped Model Object property values.
```swift
public func addGroup(name: String) -> Bool
```
### addGroup
Adds a Group name to the list of Groups if it does not exist.
```swift
public func hasGroup(name: String) -> Bool
```
### hasGroup
Checks whether the Node is a part of the Group name passed or not.
```swift
public func removeGroup(name: String) -> Bool
```
### removeGroup
Removes a Group name from the list of Groups if it exists.
```swift
public var groups: OrderedSet<String>
```
### groups
Retrieves the Groups the Action is a part of.
```swift
public var properties: Tree<String, AnyObject>
```
### properties
Retrieves the Properties the Node is a part of.
```swift
public var subjects: MultiTree<String, Entity>
```
### subjects
Retrieves a MultiTree of Entity Objects. Where the key is the type
		of Entity, and the value is the Entity instance.
```swift
public var objects: MultiTree<String, Entity>
```
### objects
Retrieves a MultiTree of Entity Objects. Where the key is the type
		of Entity, and the value is the Entity instance.
```swift
public func addSubject(entity: Entity!) -> Bool
```
### addSubject
Adds a Entity Model Object to the Subject Set.
```swift
public func removeSubject(entity: Entity!) -> Bool
```
### removeSubject
Removes a Entity Model Object from the Subject Set.
```swift
public func hasSubject(entity: Entity!) -> Bool
```
### hasSubject
Checks if a Entity exists in the Subjects Set.
```swift
public func addObject(entity: Entity!) -> Bool
```
### addObject
Adds a Entity Object to the Object Set.
```swift
public func removeObject(entity: Entity!) -> Bool
```
### removeObject
Removes a Entity Model Object from the Object Set.
```swift
public func hasObject(entity: Entity!) -> Bool
```
### hasObject
Checks if a Entity exists in the Objects Set.
```swift
public func delete()
```
### delete
Marks the Model Object to be deleted from the Graph.
```swift
public var description: String
```

```swift
public func ==(lhs: Action, rhs: Action) -> Bool
```