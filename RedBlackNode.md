### Used internally by the RedBlackTree data structure to store pointers to nodes and satellite data.

```swift
internal class RedBlackNode<Key : Comparable, Value> : Comparable, Equatable, Printable
```
### description

```swift
internal var description: String
```
### init

```swift
internal init()
```
### init

```swift
internal init(parent: NodeType, sentinel: NodeType, key: Key, value: Value?)
```
