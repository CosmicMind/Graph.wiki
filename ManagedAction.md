### init

```swift
convenience internal init(type: String!)
```
### properties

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

```swift
internal func delete()
```
### addPropertySetObject

```swift
func addPropertySetObject(value: ActionProperty)
```
### removePropertySetObject

```swift
func removePropertySetObject(value: ActionProperty)
```
### addGroupSetObject

```swift
func addGroupSetObject(value: ActionGroup)
```
### removeGroupSetObject

```swift
func removeGroupSetObject(value: ActionGroup)
```
