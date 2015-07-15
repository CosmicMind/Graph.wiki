### Used internally by the RedBlackTree data structure to store pointers to nodes and satellite data.
 
```swift
internal class RedBlackNode<Key : Comparable, Value> : Comparable, Equatable, Printable
```
### description
Conforms to the Printable Protocol. 
```swift
internal var description: String
```
### init
Constructor used for sentinel nodes. 
```swift
internal init()
```
### init
Constructor used for nodes that store data. 
```swift
internal init(parent: NodeType, sentinel: NodeType, key: Key, value: Value?)
```
