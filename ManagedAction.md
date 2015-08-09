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
internal func addGroup(name: String!) -> Bool
```
### hasGroup

```swift
internal func hasGroup(name: String!) -> Bool
```
### removeGroup

```swift
internal func removeGroup(name: String!) -> Bool
```
### addSubject

```swift
internal func addSubject(entity: ManagedEntity!) -> Bool
```
### removeSubject

```swift
internal func removeSubject(entity: ManagedEntity!) -> Bool
```
### addObject

```swift
internal func addObject(entity: ManagedEntity!) -> Bool
```
### removeObject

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
