### The following is a RedBlackTree implementation with an Order Statistic.
The power of the Order Statistic allows the RedBlackTree to reliably operate in log(n) time, while maintaining order of the nodes as if in a sorted Array. Also, it is possible to specifiy a unique keyed tree or non-unique keyed tree.  
```swift
public class RedBlackTree<Key : Comparable, Value> : Probability<Key>, CollectionType, Printable
```
### internalDescription
Returns a String with only the node data for all nodes in the Tree. 
```swift
internal var internalDescription: String
```
### description
Conforms to the Printable Protocol. Outputs the data in the Tree in a readable format. 
```swift
public var description: String
```
### first
Get the first node value in the tree, this is the first node based on the order of keys where k1 <= k2 <= Key3 ... <= Keyn 
```swift
public var first: Value?
```
### last
Get the last node value in the tree, this is the last node based on the order of keys where k1 <= k2 <= Key3 ... <= Keyn 
```swift
public var last: Value?
```
### isEmpty
A boolean of whether the RedBlackTree is empty. 
```swift
public var isEmpty: Bool
```
### startIndex
Conforms to the CollectionType Protocol. 
```swift
public var startIndex: Int
```
### endIndex
Conforms to the CollectionType Protocol. 
```swift
public var endIndex: Int
```
### init
Constructor where the tree is guaranteed to store non-unique keys. 
```swift
public override init()
```
### init
Constructor where the tree is optionally allowed to store uniqe or non-unique keys. 
```swift
public init(unique: Bool)
```
### generate
Conforms to the SequenceType Protocol. Returns the next value in the sequence of nodes using index values [0...n-1]. 
```swift
public func generate() -> Generator
```
### countOf
Conforms to ProbabilityType protocol. 
```swift
public override func countOf(keys: Key...) -> Int
```
### countOf
Conforms to ProbabilityType protocol. 
```swift
public override func countOf(keys: Array<Key>) -> Int
```
### insert
Insert a node in the tree. 
```swift
public func insert(key: Key, value: Value?) -> Bool
```
### remove
Removes a node from the tree based on the key value given. If the tree allows non-unique keys, then all keys matching the given key value will be removed. 
```swift
public func remove(key: Key) -> Bool
```
### removeAll
Remove all nodes from the tree. 
```swift
public func removeAll()
```
### update
Updates a node for the given key value. If the tree allows non-unique keys, then all keys matching the given key value will be updated. 
```swift
public func update(key: Key, value: Value?) -> Bool
```
### find
Finds the first instance in a non-unique tree and only instance in unique tree of a given keyed node. 
```swift
public func find(key: Key) -> Value?
```
### operator [0...count - 1]
Allows array like access of the index. Items are kept in order, so when iterating through the items, they are returned in their ordered form. 
```swift
public subscript(index: Int) -> Element
```
### operator ["key 1"..."key 2"]
Property key mapping. If the key type is a String, this feature allows access like a Dictionary. 
```swift
public subscript(name: String) -> Value?
```
### select
Searches for a node based on the order statistic value. 
```swift
internal func select(x: NodeType, order: Int) -> NodeType
```
### internalInsert
Insert a new node with the given key and value. 
```swift
private func internalInsert(key: Key, value: Value?) -> NodeType
```
### insertCleanUp
The clean up procedure needed to maintain the RedBlackTree balance. 
```swift
private func insertCleanUp(var z: NodeType)
```
### internalRemove
Removes a node with the given key value and returns that node. If the value does not exist, the sentinel is returned. 
```swift
private func internalRemove(key: Key) -> NodeType
```
### removeCleanUp
After a successful removal of a node, the RedBlackTree is rebalanced by this method. 
```swift
private func removeCleanUp(var x: NodeType)
```
### minimum
Finds the minimum keyed node. 
```swift
private func minimum(var x: NodeType) -> NodeType
```
### transplant
Swaps two subtrees in the tree. 
```swift
private func transplant(u: NodeType, v: NodeType)
```
### leftRotate
Rotates the nodes to satisfy the RedBlackTree balance property. 
```swift
private func leftRotate(x: NodeType)
```
### rightRotate
Rotates the nodes to satisfy the RedBlackTree balance property. 
```swift
private func rightRotate(y: NodeType)
```
### internalFindByKey
Finds a node with a given key value. 
```swift
private func internalFindByKey(key: Key) -> NodeType
```
### internalSelect
Internally searches for a node by the order statistic value. 
```swift
private func internalSelect(x: NodeType, order: Int) -> NodeType
```
### internalCount
Traverses the Tree while counting number of times a key appears. 
```swift
private func internalCount(key: Key, node: NodeType, inout count: Int)
```
### isIndexValid
Checks the validation of the index being within range of 0...n-1. 
```swift
private func isIndexValid(index: Int) -> Bool
```
