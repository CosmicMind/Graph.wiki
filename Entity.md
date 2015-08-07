### init
Initializes Entity with a given ManagedEntity. 
```swift
internal init(entity: ManagedEntity!)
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
Retrieves the Groups the Entity is a part of. 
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
public var properties: OrderedDictionary<String, AnyObject>
```
### actions
Retrieves an OrderedMultiDictionary of Action objects. Where the key 
```swift
is the type of Action and the value is the Action instance.
    
    public var actions: OrderedMultiDictionary<String, Action>
```
### actionsWhenSubject
Retrieves an OrderedMultiDictionary of Action objects. Where the key  is the type of Action and the value is the Action instance.  The Actions included are those when the Entity is the subject of 
```swift
the Action.
    
    public var actionsWhenSubject: OrderedMultiDictionary<String, Action>
```
### actionsWhenObject
Retrieves an OrderedMultiDictionary of Action objects. Where the key  is the type of Action and the value is the Action instance.  The Actions included are those when the Entity is the object of  the Action.
```swift

    public var actionsWhenObject: OrderedMultiDictionary<String, Action>
```
### bonds
Retrieves an OrderedMultiDictionary of Bond objects. Where the key  is the type of Bond and the value is the Bond instance.
```swift

    public var bonds: OrderedMultiDictionary<String, Bond>
```
### bondsWhenSubject
Retrieves a MultiDictionary of Bond objects. Where the key  is the type of Bond and the value is the Bond instance.  The Bonds included are those when the Entity is the subject of  the Bond.
```swift

    public var bondsWhenSubject: OrderedMultiDictionary<String, Bond>
```
### bondsWhenObject
Retrieves an OrderedMultiDictionary of Bond objects. Where the key  is the type of Bond and the value is the Bond instance.  The Bonds included are those when the Entity is the object of  the Bond.
```swift

    public var bondsWhenObject: OrderedMultiDictionary<String, Bond>
```
### delete

```swift
Marks the Model Object to be deleted from the Graph.
    
    public func delete()
```
