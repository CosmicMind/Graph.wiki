### description
Conforms to the Printable Protocol. Outputs the  data in the OrderedMultiDictionary in a readable format. 
```swift
public var description: String
```
### first
Get the first (key, value) pair.  k1 <= k2 <= K3 ... <= Kn 
```swift
public var first: (key: Key, value: Value?)?
```
### last
Get the last (key, value) pair.  k1 <= k2 <= K3 ... <= Kn 
```swift
public var last: (key: Key, value: Value?)?
```
### isEmpty
A boolean of whether the OrderedMultiDictionary is empty. 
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
Returns an array of the key values in ordered. 
```swift
public var keys: OrderedMultiDictionary.OrderedKey
```
### values
Returns an array of the values that are ordered based  on the key ordering. 
```swift
public var values: OrderedMultiDictionary.OrderedValue
```
### init
Constructor. 
```swift
public override init()
```
### init
Constructor. 
```swift
public convenience init(elements: (Key, Value?)...)
```
### init
Constructor. 
```swift
public convenience init(elements: Array<(Key, Value?)>)
```
### generate
Conforms to the SequenceType Protocol. Returns  the next value in the sequence of nodes using  index values [0...n-1]. 
```swift
public func generate() -> OrderedMultiDictionary.Generator
```
### operator [key 1...key n]
Property key mapping. If the key type is a  String, this feature allows access like a  Dictionary. 
```swift
public subscript(key: Key) -> Value?
```
### operator [0...count - 1]
Allows array like access of the index.  Items are kept in order, so when iterating  through the items, they are returned in their  ordered form. 
```swift
public subscript(index: Int) -> (key: Key, value: Value?)
```
### indexOf
Returns the Index of a given member, or nil if the member is not present in the set. 
```swift
public func indexOf(keys: Key...) -> OrderedMultiDictionary.OrderedIndex
```
### indexOf
Returns the Index of a given member, or nil if the member is not present in the set. 
```swift
public func indexOf(keys: Array<Key>) -> OrderedMultiDictionary.OrderedIndex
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
Inserts a list of (Key, Value?) pairs. 
```swift
public func insert(elements: (Key, Value?)...)
```
### insert
Inserts an array of (Key, Value?) pairs. 
```swift
public func insert(elements: Array<(Key, Value?)>)
```
### removeValueForKeys
Removes key / value pairs based on the key value given. 
```swift
public func removeValueForKeys(keys: Key...) -> OrderedMultiDictionary<Key, Value>?
```
### removeValueForKeys
Removes key / value pairs based on the key value given. 
```swift
public func removeValueForKeys(keys: Array<Key>) -> OrderedMultiDictionary<Key, Value>?
```
### removeAll
Remove all nodes from the tree. 
```swift
public func removeAll()
```
### updateValue
Updates a node for the given key value.  All keys matching the given key value will be updated. 
```swift
public func updateValue(value: Value?, forKey: Key)
```
### findValueForKey
Finds the value for key passed. 
```swift
public func findValueForKey(key: Key) -> Value?
```
### search
Accepts a list of keys and returns a subset  OrderedMultiDictionary with the given values if they exist. 
```swift
public func search(keys: Key...) -> OrderedMultiDictionary.OrderedSearch
```
### search
Accepts an array of keys and returns a subset  OrderedMultiDictionary with the given values if they exist. 
```swift
public func search(keys: Array<Key>) -> OrderedMultiDictionary.OrderedSearch
```
### traverse
Traverses the OrderedMultiDictionary, looking for a key match. 
```swift
internal func traverse(key: Key, node: OrderedMultiDictionary.OrderedNode, inout dict: OrderedMultiDictionary.OrderedSearch)
```
