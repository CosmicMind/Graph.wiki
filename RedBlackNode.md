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
internal init(parent: RedBlackNode<Key, Value>, sentinel: RedBlackNode<Key, Value>, key: Key, value: Value?)
```
