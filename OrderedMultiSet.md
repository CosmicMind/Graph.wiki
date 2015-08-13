### isStrictSupersetOf
Returns true if the set is a superset of a finite sequence as a Set but not equal. 
```swift
public func isStrictSupersetOf(set: OrderedMultiSet<Element>) -> Bool
```
### isSupersetOf
Returns true if the set is a superset of a finite sequence as a Set. 
```swift
public func isSupersetOf(set: OrderedMultiSet<Element>) -> Bool
```
### isStrictSubsetOf
Returns true if the set is a subset of a finite sequence as a Set but not equal. 
```swift
public func isStrictSubsetOf(set: OrderedMultiSet<Element>) -> Bool
```
### isSubsetOf
Returns true if the set is a subset of a finite sequence as a Set. 
```swift
public func isSubsetOf(set: OrderedMultiSet<Element>) -> Bool
```
### isDisjointWith
Returns true if no elements in the set are in a finite sequence of Sets. 
```swift
public func isDisjointWith(set: OrderedMultiSet<Element>) -> Bool
```
### exclusiveOrInPlace
For each element of a finite sequence, remove it from the set if it is a  common element, otherwise add it to the set. Repeated elements of the sequence will be  ignored. 
```swift
public func exclusiveOrInPlace(set: OrderedMultiSet<Element>)
```
### exclusiveOr
Return a new set with elements that are either in the set or a finite sequence but do not occur in both. 
```swift
public func exclusiveOr(set: OrderedMultiSet<Element>) -> OrderedMultiSet<Element>
```
### subtractInPlace
Remove all elements in the set that occur in a finite sequence of Sets. 
```swift
public func subtractInPlace(set: OrderedMultiSet<Element>)
```
### subtract
Return a new set with elements in this set that do not occur in a finite sequence of Sets. 
```swift
public func subtract(set: OrderedMultiSet<Element>) -> OrderedMultiSet<Element>
```
### unionInPlace
Return a new Set with items in both this set and a finite sequence of Sets. 
```swift
public func unionInPlace(set: OrderedMultiSet<Element>)
```
### union
Return a new Set with items in both this set and a finite sequence of Sets. 
```swift
public func union(set: OrderedMultiSet<Element>) -> OrderedMultiSet<Element>
```
### intersectInPlace
Insert elements of a finite sequence of Sets. 
```swift
public func intersectInPlace(set: OrderedMultiSet<Element>)
```
### intersect
Return a new set with elements common to this set and a finite sequence of Sets. 
```swift
public func intersect(set: OrderedMultiSet<Element>) -> OrderedMultiSet<Element>
```
### removeAll
Remove all nodes from the tree. 
```swift
public func removeAll()
```
### remove
Removes elements from the OrderedMultiSet. 
```swift
public func remove(elements: Array<Element>) -> OrderedMultiSet<Element>?
```
### remove
Removes elements from the OrderedMultiSet. 
```swift
public func remove(elements: Element...) -> OrderedMultiSet<Element>?
```
### insert
Inserts new elements into the OrderedMultiSet. 
```swift
public func insert(elements: Array<Element>)
```
### insert
Inserts new elements into the OrderedMultiSet. 
```swift
public func insert(elements: Element...)
```
### countOf
Conforms to ProbabilityType protocol. 
```swift
public override func countOf(elements: Array<Element>) -> Int
```
### countOf
Conforms to ProbabilityType protocol. 
```swift
public override func countOf(elements: Element...) -> Int
```
### contains
A boolean check if an array of values exist  in the set. 
```swift
public func contains(elements: Array<Element>) -> Bool
```
### contains
A boolean check if values exists  in the set. 
```swift
public func contains(elements: Element...) -> Bool
```
### indexOf
Returns the Index of a given member, or nil if the member is not present in the set. 
```swift
public func indexOf(elements: Array<Element>) -> OrderedMultiSet.OrderedIndex
```
### indexOf
Returns the Index of a given member, or nil if the member is not present in the set. 
```swift
public func indexOf(elements: Element...) -> OrderedMultiSet.OrderedIndex
```
### operator [0...count - 1]
Allows array like access of the index.  Items are kept in order, so when iterating  through the items, they are returned in their  ordered form. 
```swift
public subscript(index: Int) -> Element
```
### generate
Conforms to the SequenceType Protocol. Returns  the next value in the sequence of nodes using  index values [0...n-1]. 
```swift
public func generate() -> OrderedMultiSet.Generator
```
### init
Constructor 
```swift
public convenience init(elements: Array<Element>)
```
### init
Constructor 
```swift
public convenience init(elements: Element...)
```
### init
Constructor 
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
Get the last node value in the tree, this is  the last node based on the order of keys where  k1 <= k2 <= K3 ... <= Kn 
```swift
public var last: Element?
```
### first
Get the first node value in the tree, this is  the first node based on the order of keys where  k1 <= k2 <= K3 ... <= Kn 
```swift
public var first: Element?
```
### description
Conforms to the Printable Protocol. Outputs the  data in the OrderedMultiSet in a readable format. 
```swift
public var description: String
```
