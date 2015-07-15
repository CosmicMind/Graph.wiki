### init

```swift
internal init(bond: ManagedBond!)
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
### subject

```swift
public var subject: Entity?
```
### object

```swift
public var object: Entity?
```
### delete

```swift
public func delete()
```
