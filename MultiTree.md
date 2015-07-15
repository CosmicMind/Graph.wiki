### A powerful data structure that is backed by a RedBlackTree using an order

```swift
public class MultiTree<Key : Comparable, Value> : RedBlackTree<Key, Value>
```
### description

```swift
public override var description: String
```
### init

```swift
public override init()
```
### search

```swift
public func search(keys: Key...) -> TreeType
```
### search

```swift
public func search(array: Array<Key>) -> TreeType
```
### subtree

```swift
internal func subtree(key: Key, node: NodeType, inout tree: TreeType)
```
