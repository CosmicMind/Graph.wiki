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
### delete
Marks the Model Object to be deleted from the Graph. 
```swift
internal func delete()
```
### addPropertySetObject
Adds the Property to the propertySet for the Bond. 
```swift
func addPropertySetObject(value: BondProperty)
```
### removePropertySetObject
Removes the Property to the propertySet for the Bond. 
```swift
func removePropertySetObject(value: BondProperty)
```
### addGroupSetObject
Adds the Group to the groupSet for the Bond. 
```swift
func addGroupSetObject(value: BondGroup)
```
### removeGroupSetObject
Removes the Group to the groupSet for the Bond. 
```swift
func removeGroupSetObject(value: BondGroup)
```
