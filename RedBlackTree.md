### internalDescription
Returns a String with only the node data for all  nodes in the Tree. 
```swift
internal var internalDescription: String
```
### description
Conforms to the Printable Protocol. Outputs the  data in the Tree in a readable format. 
```swift
public var description: String
```
### first
Get the first node value in the tree, this is  the first node based on the order of keys where  k1 <= k2 <= Key3 ... <= Keyn  :returns: (key: Key, value: Value?)? 
```swift
public var first: (key: Key, value: Value?)?
```
### last
Get the last node value in the tree, this is  the last node based on the order of keys where  k1 <= k2 <= Key3 ... <= Keyn  :returns: (key: Key, value: Value?)? 
```swift
public var last: (key: Key, value: Value?)?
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
### keys
Returns an array of the key values in ordered.  :returns: Array Key 
```swift
public var keys: Array<Key>
```
### values
Returns an array of the values that are ordered based  on the key ordering.  :returns: Array Value 
```swift
public var values: Array<Value>
```
### init
Constructor where the tree is guaranteed to store  non-unique keys. 
```swift
public override init()
```
### init
Constructor where the tree is optionally allowed  to store uniqe or non-unique keys.  :param: uniqueKeys Bool Set the keys to be unique. 
```swift
public init(uniqueKeys: Bool)
```
### generate
Conforms to the SequenceType Protocol. Returns  the next value in the sequence of nodes using  index values [0...n-1]. 
```swift
public func generate() -> RedBlackTree.Generator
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
Insert a key / value pair. 
```swift
public func insert(key: Key, value: Value?) -> Bool
```
### insert
Inserts a list of (Key, Value?) pairs.  :param: nodes (Key, Value?)... Elements to insert. 
```swift
public func insert(nodes: (Key, Value?)...)
```
### insert
Inserts an array of (Key, Value?) pairs.  :param: nodes Array<(Key, Value?)> Elements to insert. 
```swift
public func insert(nodes: Array<(Key, Value?)>)
```
### removeValueForKey
Removes a node from the tree based on the key value given.  If the tree allows non-unique keys, then all keys matching  the given key value will be removed.  :returns: Value?  :TODO: Think about return callback. Not all removed values are returned in a   Multi type structure. 
```swift
public func removeValueForKey(key: Key) -> Value?
```
### removeInstanceOfValueForKey
Removes a single instance of a value for a key. This is  important when using non-unique keys. One a single instance of the key  is removed reather than all.  :returns: Value? 
```swift
public func removeInstanceOfValueForKey(key: Key) -> Value?
```
### removeAll
Remove all nodes from the tree. 
```swift
public func removeAll()
```
### updateValue
Updates a node for the given key value.  If the tree allows non-unique keys, then all keys matching  the given key value will be updated. 
```swift
public func updateValue(value: Value?, forKey: Key)
```
### findValueForKey
Finds the first instance in a non-unique tree and only instance  in isUniquelyKeyed tree of a given keyed node. 
```swift
public func findValueForKey(key: Key) -> Value?
```
### operator [0...count - 1]
Allows array like access of the index.  Items are kept in order, so when iterating  through the items, they are returned in their  ordeisRed form. 
```swift
public subscript(index: Int) -> (key: Key, value: Value?)
```
### indexOf
Returns the Index of a given member, or nil if the member is not present in the set.  :returns: RedBlackTree.OrderedIndex 
```swift
public func indexOf(keys: Key...) -> RedBlackTree.OrderedIndex
```
### indexOf
Returns the Index of a given member, or nil if the member is not present in the set.  :returns: RedBlackTree.OrderedIndex 
```swift
public func indexOf(keys: Array<Key>) -> RedBlackTree.OrderedIndex
```
### operator ["key1"..."keyN"]
Property key mapping. If the key type is a  String, this feature allows access like a  Dictionary. 
```swift
public subscript(key: Key) -> Value?
```
### internalInsert
Insert a new node with the given key and value. 
```swift
private func internalInsert(key: Key, value: Value?) -> RedBlackNode<Key, Value>
```
### insertCleanUp
The clean up procedure needed to maintain the RedBlackTree balance. 
```swift
private func insertCleanUp(var z: RedBlackNode<Key, Value>)
```
### internalRemoveValueForKey
Removes a node with the given key value and returns that  node. If the value does not exist, the sentinel is returned. 
```swift
private func internalRemoveValueForKey(key: Key) -> RedBlackNode<Key, Value>
```
### removeCleanUp
After a successful removal of a node, the RedBlackTree  is rebalanced by this method. 
```swift
private func removeCleanUp(var x: RedBlackNode<Key, Value>)
```
### minimum
Finds the minimum keyed node. 
```swift
private func minimum(var x: RedBlackNode<Key, Value>) -> RedBlackNode<Key, Value>
```
### transplant
Swaps two subTrees in the tree. 
```swift
private func transplant(u: RedBlackNode<Key, Value>, v: RedBlackNode<Key, Value>)
```
### leftRotate
Rotates the nodes to satisfy the RedBlackTree  balance property. 
```swift
private func leftRotate(x: RedBlackNode<Key, Value>)
```
### rightRotate
Rotates the nodes to satisfy the RedBlackTree  balance property. 
```swift
private func rightRotate(y: RedBlackNode<Key, Value>)
```
### internalFindNodeForKey
Finds a node with a given key value. 
```swift
private func internalFindNodeForKey(key: Key) -> RedBlackNode<Key, Value>
```
### internalSelect
Internally searches for a node by the order statistic value. 
```swift
private func internalSelect(x: RedBlackNode<Key, Value>, order: Int) -> RedBlackNode<Key, Value>
```
### internalCount
Traverses the Tree while counting number of times a key appears. 
```swift
private func internalCount(key: Key, node: RedBlackNode<Key, Value>, inout count: Int)
```
### internalUpdateValue
Traverses the Tree and updates all the values that match the key. 
```swift
private func internalUpdateValue(value: Value?, forKey: Key, node: RedBlackNode<Key, Value>)
```
### internalOrder
Traverses the Tree for the internal order statistic of a key. 
```swift
private func internalOrder(var x: RedBlackNode<Key, Value>) -> Int
```
### traverseOrder
Traverses the Tree, looking for a key match of order values. 
```swift
private func traverseOrder(key: Key, node: RedBlackNode<Key, Value>, inout tree: RedBlackTree<Key, Int>)
```
### validateIndex
Checks the validation of the index being within range of 0...n-1. 
```swift
private func validateIndex(index: Int) -> Bool
```
