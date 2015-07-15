### The following is a RedBlackTree implementation with an Order Statistic.

```swift
public class RedBlackTree<Key : Comparable, Value> : Probability<Key>, CollectionType, Printable
```
### internalDescription

```swift
internal var internalDescription: String
```
### description

```swift
public var description: String
```
### first

```swift
public var first: Value?
```
### last

```swift
public var last: Value?
```
### isEmpty

```swift
public var isEmpty: Bool
```
### startIndex

```swift
public var startIndex: Int
```
### endIndex

```swift
public var endIndex: Int
```
### init

```swift
public override init()
```
### init

```swift
public init(unique: Bool)
```
### generate

```swift
public func generate() -> Generator
```
### countOf

```swift
public override func countOf(keys: Key...) -> Int
```
### countOf

```swift
public override func countOf(keys: Array<Key>) -> Int
```
### insert

```swift
public func insert(key: Key, value: Value?) -> Bool
```
### remove

```swift
public func remove(key: Key) -> Bool
```
### removeAll

```swift
public func removeAll()
```
### update

```swift
public func update(key: Key, value: Value?) -> Bool
```
### find

```swift
public func find(key: Key) -> Value?
```
### operator [0...count - 1]

```swift
public subscript(index: Int) -> Element
```
### operator ["key 1"..."key 2"]

```swift
public subscript(name: String) -> Value?
```
### select

```swift
internal func select(x: NodeType, order: Int) -> NodeType
```
### internalInsert

```swift
private func internalInsert(key: Key, value: Value?) -> NodeType
```
### insertCleanUp

```swift
private func insertCleanUp(var z: NodeType)
```
### internalRemove

```swift
private func internalRemove(key: Key) -> NodeType
```
### removeCleanUp

```swift
private func removeCleanUp(var x: NodeType)
```
### minimum

```swift
private func minimum(var x: NodeType) -> NodeType
```
### transplant

```swift
private func transplant(u: NodeType, v: NodeType)
```
### leftRotate

```swift
private func leftRotate(x: NodeType)
```
### rightRotate

```swift
private func rightRotate(y: NodeType)
```
### internalFindByKey

```swift
private func internalFindByKey(key: Key) -> NodeType
```
### internalSelect

```swift
private func internalSelect(x: NodeType, order: Int) -> NodeType
```
### internalCount

```swift
private func internalCount(key: Key, node: NodeType, inout count: Int)
```
### isIndexValid

```swift
private func isIndexValid(index: Int) -> Bool
```
