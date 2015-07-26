### init
Initializes the Model Object with e a given type. 
```swift
convenience internal init(type: String!)
```
### properties
Allows for Dictionary style coding, which maps to the internal properties Dictionary.    
```swift
internal subscript(name: String) -> AnyObject?
```
### addGroup

```swift
Adds a Group name to the list of Groups if it does not exist.
    
    internal func addGroup(name: String!) -> Bool
```
### hasGroup

```swift
Checks whether the Node is a part of the Group name passed or not.
    
    internal func hasGroup(name: String!) -> Bool
```
### removeGroup

```swift
Removes a Group name from the list of Groups if it exists.
    
    internal func removeGroup(name: String!) -> Bool
```
### addSubject

```swift
Adds a ManagedEntity Model Object to the Subject Set.
    
    internal func addSubject(entity: ManagedEntity!) -> Bool
```
### removeSubject

```swift
Removes a ManagedEntity Model Object from the Subject Set.
    
    internal func removeSubject(entity: ManagedEntity!) -> Bool
```
### addObject

```swift
Adds a ManagedEntity Model Object to the Object Set.
    
    internal func addObject(entity: ManagedEntity!) -> Bool
```
### removeObject

```swift
Removes a ManagedEntity Model Object from the Object Set.
    
    internal func removeObject(entity: ManagedEntity!) -> Bool
```
### delete
Marks the Model Object to be deleted from the Graph. 
```swift
internal func delete()
```
### addPropertySetObject
Adds the Property to the propertySet for the Action. 
```swift
func addPropertySetObject(value: ActionProperty)
```
### removePropertySetObject
Removes the Property to the propertySet for the Action. 
```swift
func removePropertySetObject(value: ActionProperty)
```
### addGroupSetObject
Adds the Group to the groupSet for the Action. 
```swift
func addGroupSetObject(value: ActionGroup)
```
### removeGroupSetObject
Removes the Group to the groupSet for the Action. 
```swift
func removeGroupSetObject(value: ActionGroup)
```
