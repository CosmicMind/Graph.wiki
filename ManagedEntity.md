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
### delete
Marks the Model Object to be deleted from the Graph. 
```swift
internal func delete()
```
### addActionSubjectSetObject
Adds the Action to the actionSubjectSet for the Entity. 
```swift
func addActionSubjectSetObject(value: ManagedAction)
```
### removeActionSubjectSetObject
Removes the Action to the actionSubjectSet for the Entity. 
```swift
func removeActionSubjectSetObject(value: ManagedAction)
```
### addActionObjectSetObject
Adds the Action to the actionObjectSet for the Entity. 
```swift
func addActionObjectSetObject(value: ManagedAction)
```
### removeActionObjectSetObject
Removes the Action to the actionObjectSet for the Entity. 
```swift
func removeActionObjectSetObject(value: ManagedAction)
```
### addBondSubjectSetObject
Adds the Bond to the bondSubjectSet for the Entity. 
```swift
func addBondSubjectSetObject(value: ManagedBond)
```
### removeBondSubjectSetObject
Removes the Bond to the bondSubjectSet for the Entity. 
```swift
func removeBondSubjectSetObject(value: ManagedBond)
```
### addBondObjectSetObject
Adds the Bond to the bondObjectSet for the Entity. 
```swift
func addBondObjectSetObject(value: ManagedBond)
```
### removeBondObjectSetObject
Removes the Bond to the bondObjectSet for the Entity. 
```swift
func removeBondObjectSetObject(value: ManagedBond)
```
### addPropertySetObject
Adds the Property to the propertySet for the Entity. 
```swift
func addPropertySetObject(value: EntityProperty)
```
### removePropertySetObject
Removes the Property to the propertySet for the Entity. 
```swift
func removePropertySetObject(value: EntityProperty)
```
### addGroupSetObject
Adds the Group to the groupSet for the Entity. 
```swift
func addGroupSetObject(value: EntityGroup)
```
### removeGroupSetObject
Removes the Group to the groupSet for the Entity. 
```swift
func removeGroupSetObject(value: EntityGroup)
```
