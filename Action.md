```swift
public class Action: NSObject
```
```swift
internal let node: ManagedAction
```
```swift
public var nodeClass: String
```
```swift
public var type: String
```
```swift
public var id: String
```
```swift
public var createdDate: NSDate
```
```swift
public func addGroup(name: String) -> Bool
```
```swift
public func hasGroup(name: String) -> Bool
```
```swift
public func removeGroup(name: String!) -> Bool
```
```swift
public var groups: OrderedSet
```
```swift
public var properties: Tree
```
```swift
public var subjects: MultiTree
```
```swift
public var objects: MultiTree
```
```swift
public func addSubject(entity: Entity!) -> Bool
```
```swift
public func removeSubject(entity: Entity!) -> Bool
```
```swift
public func hasSubject(entity: Entity!) -> Bool
```
```swift
public func addObject(entity: Entity!) -> Bool
```
```swift
public func removeObject(entity: Entity!) -> Bool
```
```swift
public func hasObject(entity: Entity!) -> Bool
```
```swift
public func delete()
```
```swift
public var description: String
```