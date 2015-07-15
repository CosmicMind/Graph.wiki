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
