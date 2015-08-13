### delete

```swift
public func delete()
```
### bondsWhenObject
Retrieves an OrderedMultiDictionary of Bond objects. Where the key  is the type of Bond and the value is the Bond instance.  The Bonds included are those when the Entity is the object of  the Bond.
```swift
public var bondsWhenObject: OrderedMultiDictionary<String, Bond>
```
### bondsWhenSubject
Retrieves a MultiDictionary of Bond objects. Where the key  is the type of Bond and the value is the Bond instance.  The Bonds included are those when the Entity is the subject of  the Bond.
```swift
public var bondsWhenSubject: OrderedMultiDictionary<String, Bond>
```
### bonds
Retrieves an OrderedMultiDictionary of Bond objects. Where the key  is the type of Bond and the value is the Bond instance.
```swift
public var bonds: OrderedMultiDictionary<String, Bond>
```
### actionsWhenObject
Retrieves an OrderedMultiDictionary of Action objects. Where the key  is the type of Action and the value is the Action instance.  The Actions included are those when the Entity is the object of  the Action.
```swift
public var actionsWhenObject: OrderedMultiDictionary<String, Action>
```
### actionsWhenSubject
Retrieves an OrderedMultiDictionary of Action objects. Where the key  is the type of Action and the value is the Action instance.  The Actions included are those when the Entity is the subject of 
```swift
public var actionsWhenSubject: OrderedMultiDictionary<String, Action>
```
### actions
Retrieves an OrderedMultiDictionary of Action objects. Where the key 
```swift
public var actions: OrderedMultiDictionary<String, Action>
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
Retrieves the Groups the Entity is a part of. 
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
