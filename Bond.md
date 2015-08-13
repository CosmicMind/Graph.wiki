### delete

```swift
public func delete()
```
### object

```swift
public var object: Entity?
```
### subject

```swift
public var subject: Entity?
```
### properties
Retrieves the Properties the Node is a part of. 
```swift
public var properties: OrderedDictionary<String, AnyObject>
```
### properties
Allows for Dictionary style coding, which maps to the wrapped Model Object property values. 
```swift
public subscript(name: String) -> AnyObject?
```
### removeGroup
Removes a Group name from the list of Groups if it exists. 
```swift
public func removeGroup(name: String) -> Bool
```
### hasGroup
Checks whether the Node is a part of the Group name passed or not. 
```swift
public func hasGroup(name: String) -> Bool
```
### addGroup
Adds a Group name to the list of Groups if it does not exist. 
```swift
public func addGroup(name: String) -> Bool
```
### groups
Retrieves the Groups the Bond is a part of. 
```swift
public var groups: OrderedSet<String>
```
### createdDate
Retrieves the date the Model Object was created. 
```swift
public var createdDate: NSDate
```
### init
An initializer for the wrapped Model Object with a given type. 
```swift
public convenience init(type: String)
```
