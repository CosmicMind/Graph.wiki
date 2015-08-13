### operator ["key1"..."keyN"]
Property key mapping. If the key type is a  String, this feature allows access like a  Dictionary. 
```swift
public subscript(key: Key) -> Value?
```
### indexOf
Returns the Index of a given member, or nil if the member is not present in the set. 
```swift
public func indexOf(keys: Array<Key>) -> RedBlackTree.OrderedIndex
```
### indexOf
Returns the Index of a given member, or nil if the member is not present in the set. 
```swift
public func indexOf(keys: Key...) -> RedBlackTree.OrderedIndex
```
### operator [0...count - 1]
Allows array like access of the index.  Items are kept in order, so when iterating  through the items, they are returned in their  ordeisRed form. 
```swift
public subscript(index: Int) -> (key: Key, value: Value?)
```
### findValueForKey
Finds the first instance in a non-unique tree and only instance  in isUniquelyKeyed tree of a given keyed node. 
```swift
public func findValueForKey(key: Key) -> Value?
```
### updateValue
Updates a node for the given key value.  If the tree allows non-unique keys, then all keys matching  the given key value will be updated. 
```swift
public func updateValue(value: Value?, forKey: Key)
```
### removeAll
Remove all nodes from the tree. 
```swift
public func removeAll()
```
### removeInstanceOfValueForKey
Removes a single instance of a value for a key. This is  important when using non-unique keys. One a single instance of the key  is removed reather than all. 
```swift
public func removeInstanceOfValueForKey(key: Key) -> Value?
```
### removeValueForKeys
Removes a key / value pairs from the tree based on the key given.  If the tree allows non-unique keys, then all keys matching  the given key will be removed. 
```swift
public func removeValueForKeys(keys: Array<Key>) -> RedBlackTree<Key, Value>?
```
### removeValueForKeys
Removes a node from the tree based on the key value given.  If the tree allows non-unique keys, then all keys matching  the given key value will be removed. 
```swift
public func removeValueForKeys(keys: Key...) -> RedBlackTree<Key, Value>?
```
### insert
Inserts an array of (Key, Value?) pairs. 
```swift
public func insert(nodes: Array<(Key, Value?)>)
```
### insert
Inserts a list of (Key, Value?) pairs. 
```swift
public func insert(nodes: (Key, Value?)...)
```
### insert
Insert a key / value pair. 
```swift
public func insert(key: Key, value: Value?) -> Bool
```
### countOf
Conforms to ProbabilityType protocol. 
```swift
public override func countOf(keys: Array<Key>) -> Int
```
### countOf
Conforms to ProbabilityType protocol. 
```swift
public override func countOf(keys: Key...) -> Int
```
### generate
Conforms to the SequenceType Protocol. Returns  the next value in the sequence of nodes using  index values [0...n-1]. 
```swift
public func generate() -> RedBlackTree.Generator
```
### init
Constructor where the tree is optionally allowed  to store uniqe or non-unique keys. 
```swift
public init(uniqueKeys: Bool)
```
### init
Constructor where the tree is guaranteed to store  non-unique keys. 
```swift
public override init()
```
### endIndex
Conforms to the CollectionType Protocol. 
```swift
public var endIndex: Int
```
### startIndex
Conforms to the CollectionType Protocol. 
```swift
public var startIndex: Int
```
### isEmpty
A boolean of whether the RedBlackTree is empty. 
```swift
public var isEmpty: Bool
```
### last
Get the last node value in the tree, this is  the last node based on the order of keys where  k1 <= k2 <= Key3 ... <= Keyn 
```swift
public var last: (key: Key, value: Value?)?
```
### first
Get the first node value in the tree, this is  the first node based on the order of keys where  k1 <= k2 <= Key3 ... <= Keyn 
```swift
public var first: (key: Key, value: Value?)?
```
### description
Conforms to the Printable Protocol. Outputs the  data in the Tree in a readable format. 
```swift
public var description: String
```
