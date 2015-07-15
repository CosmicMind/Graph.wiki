### init

```swift
internal init(action: ManagedAction!)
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
public var properties: Tree<String, AnyObject>
```
### properties

```swift
public subscript(name: String) -> AnyObject?
```
### subjects

```swift
public var subjects: MultiTree<String, Entity>
```
### objects

```swift
public var objects: MultiTree<String, Entity>
```
### addSubject

```swift
public func addSubject(entity: Entity!) -> Bool
```
### removeSubject

```swift
public func removeSubject(entity: Entity!) -> Bool
```
### hasSubject

```swift
public func hasSubject(entity: Entity!) -> Bool
```
### addObject

```swift
public func addObject(entity: Entity!) -> Bool
```
### removeObject

```swift
public func removeObject(entity: Entity!) -> Bool
```
### hasObject

```swift
public func hasObject(entity: Entity!) -> Bool
```
### delete

```swift
public func delete()
```
