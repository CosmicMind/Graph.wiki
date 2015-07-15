### init

```swift
internal init(entity: ManagedEntity!)
```
### init

```swift
public convenience init(type: String)
```
### nodeClass

```swift
public var nodeClass: String
```
### type

```swift
public var type: String
```
### id

```swift
public var id: String
```
### createdDate

```swift
public var createdDate: NSDate
```
### groups

```swift
public var groups: OrderedSet<String>
```
### addGroup

```swift
public func addGroup(name: String) -> Bool
```
### hasGroup

```swift
public func hasGroup(name: String) -> Bool
```
### removeGroup

```swift
public func removeGroup(name: String) -> Bool
```
### properties

```swift
public subscript(name: String) -> AnyObject?
```
### properties

```swift
public var properties: Tree<String, AnyObject>
```
### actions

```swift
public var actions: MultiTree<String, Action>
```
### actionsWhenSubject

```swift
public var actionsWhenSubject: MultiTree<String, Action>
```
### actionsWhenObject

```swift
public var actionsWhenObject: MultiTree<String, Action>
```
### bonds

```swift
public var bonds: MultiTree<String, Bond>
```
### bondsWhenSubject

```swift
public var bondsWhenSubject: MultiTree<String, Bond>
```
### bondsWhenObject

```swift
public var bondsWhenObject: MultiTree<String, Bond>
```
### delete

```swift
public func delete()
```
