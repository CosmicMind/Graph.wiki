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
Adds a Group name to the list of Groups if it does not exist. 
```swift
internal func addGroup(name: String!) -> Bool
```
### hasGroup
Checks whether the Node is a part of the Group name passed or not. 
```swift
internal func hasGroup(name: String!) -> Bool
```
### removeGroup
Removes a Group name from the list of Groups if it exists. 
```swift
internal func removeGroup(name: String!) -> Bool
```
### addSubject
Adds a ManagedEntity Model Object to the Subject Set. 
```swift
internal func addSubject(entity: ManagedEntity!) -> Bool
```
### removeSubject
Removes a ManagedEntity Model Object from the Subject Set. 
```swift
internal func removeSubject(entity: ManagedEntity!) -> Bool
```
### addObject
Adds a ManagedEntity Model Object to the Object Set. 
```swift
internal func addObject(entity: ManagedEntity!) -> Bool
```
### removeObject
Removes a ManagedEntity Model Object from the Object Set. 
```swift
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
