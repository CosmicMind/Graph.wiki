### A powerful data structure that is backed by a RedBlackTree using an order
statistic. This allows for manipulation and access of the data as if an array, while maintaining log(n) performance on all operations. Items in a MultiTree may not be uniquely keyed.  
```swift
public class MultiTree<Key : Comparable, Value> : RedBlackTree<Key, Value>
```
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
public func search(keys: Key...) -> TreeType
```
### search
Accepts an array of keys and returns a subset Tree with the indicated values if they exist. 
```swift
public func search(array: Array<Key>) -> TreeType
```
### subtree
Traverses the Tree and looking for a key value. This is used for internal search. 
```swift
internal func subtree(key: Key, node: NodeType, inout tree: TreeType)
```
