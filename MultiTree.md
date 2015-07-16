### description
Conforms to the Printable Protocol. Outputs the data in the MultiTree in a readable format. 
```swift
public override var description: String
```
### init
Constructor 
```swift
public override init()
```
### search
Accepts a paramter list of keys and returns a subset Tree with the indicated values if they exist. 
```swift
public func search(keys: Key...) -> MultiTree<Key, Value>
```
### search
Accepts an array of keys and returns a subset Tree with the indicated values if they exist. 
```swift
public func search(array: Array<Key>) -> MultiTree<Key, Value>
```
### subtree
Traverses the Tree and looking for a key value. This is used for internal search. 
```swift
internal func subtree(key: Key, node: RedBlackNode<Key, Value>, inout tree: MultiTree<Key, Value>)
```
