### init

```swift
internal init(action: ManagedAction!)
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
Specifies the Type the Action belongs too.  :returns: String 
```swift
public var type: String
```
### id
A unique identifier that is automatically  generated. The identifier represents the Action instance  globally amongst all data in Graph.  :returns: String 
```swift
public var id: String
```
### createdDate
Retrieves the date the Model Object was created.  :returns: NSDate 
```swift
public var createdDate: NSDate
```
### groups
Retrieves the Groups the Action is a part of.  :returns: OrderedSet<Srting> 
```swift
public var groups: OrderedSet<String>
```
### addGroup
Adds a Group name to the list of Groups if it does not exist.  :returns: Bool 
```swift
public func addGroup(name: String) -> Bool
```
### hasGroup
undefined
```swift
public func hasGroup(name: String) -> Bool
```
### removeGroup
Removes a Group name from the list of Groups if it exists.  :returns: Bool 
```swift
public func removeGroup(name: String) -> Bool
```
### properties
Retrieves the Properties the Node is a part of.  :returns: OrderedDictionary<String, AnyObject> 
```swift
public var properties: OrderedDictionary<String, AnyObject>
```
### properties
Allows for Dictionary style coding, which maps to the wrapped Model Object property values.  :returns: AnyObject? 
```swift
public subscript(name: String) -> AnyObject?
```
### subjects
Retrieves an OrderedMultiDictionary of Entity Objects. Where the key is the type  of Entity, and the value is the Entity instance.  :returns:
```swift
OrderedMultiDictionary<String, Entity>
    
    public var subjects: OrderedMultiDictionary<String, Entity>
```
### objects
Retrieves an OrderedMultiDictionary of Entity Objects. Where the key is the type  of Entity, and the value is the Entity instance.  :returns:
```swift
OrderedMultiDictionary<String, Entity>
    
    public var objects: OrderedMultiDictionary<String, Entity>
```
### addSubject
Adds a Entity Model Object to the Subject Set.  :returns:
```swift
Bool
    
    public func addSubject(entity: Entity!) -> Bool
```
### removeSubject
Removes a Entity Model Object from the Subject Set.  :returns:
```swift
Bool
    
    public func removeSubject(entity: Entity!) -> Bool
```
### hasSubject
Checks if a Entity exists in the Subjects Set.  :returns: Bool 
```swift
public func hasSubject(entity: Entity!) -> Bool
```
### addObject
Adds a Entity Object to the Object Set.  :returns:
```swift
Bool
    
    public func addObject(entity: Entity!) -> Bool
```
### removeObject
Removes a Entity Model Object from the Object Set.  :returns:
```swift
Bool
    
    public func removeObject(entity: Entity!) -> Bool
```
### hasObject
Checks if a Entity exists in the Objects Set.  :returns: Bool 
```swift
public func hasObject(entity: Entity!) -> Bool
```
### delete

```swift
Marks the Model Object to be deleted from the Graph.
    
    public func delete()
```
