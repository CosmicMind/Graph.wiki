### init
Initializes Bond with a given ManagedBond. 
```swift
internal init(bond: ManagedBond!)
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
### groups
Retrieves the Groups the Bond is a part of. 
```swift
public var groups: OrderedSet<String>
```
### addGroup
Adds a Group name to the list of Groups if it does not exist. 
```swift
public func addGroup(name: String) -> Bool
```
### hasGroup
Checks whether the Node is a part of the Group name passed or not. 
```swift
public func hasGroup(name: String) -> Bool
```
### removeGroup
Removes a Group name from the list of Groups if it exists. 
```swift
public func removeGroup(name: String) -> Bool
```
### properties
Allows for Dictionary style coding, which maps to the wrapped Model Object property values. 
```swift
public subscript(name: String) -> AnyObject?
```
### properties
Retrieves the Properties the Node is a part of. 
```swift
public var properties: Tree<String, AnyObject>
```
### subject
Retrieves an Entity Object. 
```swift
public var subject: Entity?
```
### object
Retrieves an Entity Object. 
```swift
public var object: Entity?
```
### delete
Marks the Model Object to be deleted from the Graph. 
```swift
public func delete()
```
