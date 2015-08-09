### description
Conforms to the Printable Protocol. Outputs the  data in the OrderedMultiSet in a readable format. 
```swift
public var description: String
```
### first
Get the first node value in the tree, this is  the first node based on the order of keys where  k1 <= k2 <= K3 ... <= Kn 
```swift
public var first: Element?
```
### last
Get the last node value in the tree, this is  the last node based on the order of keys where  k1 <= k2 <= K3 ... <= Kn 
```swift
public var last: Element?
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
Constructor 
```swift
public override init()
```
### init
Constructor 
```swift
public convenience init(elements: Element...)
```
### init
Constructor 
```swift
public convenience init(elements: Array<Element>)
```
### generate
Conforms to the SequenceType Protocol. Returns  the next value in the sequence of nodes using  index values [0...n-1]. 
```swift
public func generate() -> OrderedMultiSet.Generator
```
### operator [0...count - 1]
Allows array like access of the index.  Items are kept in order, so when iterating  through the items, they are returned in their  ordered form. 
```swift
public subscript(index: Int) -> Element
```
### indexOf
Returns the Index of a given member, or nil if the member is not present in the set. 
```swift
public func indexOf(elements: Element...) -> OrderedMultiSet.OrderedIndex
```
### indexOf
Returns the Index of a given member, or nil if the member is not present in the set. 
```swift
public func indexOf(elements: Array<Element>) -> OrderedMultiSet.OrderedIndex
```
### contains
A boolean check if values exists  in the set. 
```swift
public func contains(elements: Element...) -> Bool
```
### contains
A boolean check if an array of values exist  in the set. 
```swift
public func contains(elements: Array<Element>) -> Bool
```
### countOf
Conforms to ProbabilityType protocol. 
```swift
public override func countOf(elements: Element...) -> Int
```
### countOf
Conforms to ProbabilityType protocol. 
```swift
public override func countOf(elements: Array<Element>) -> Int
```
### insert
Inserts new elements into the OrderedMultiSet. 
```swift
public func insert(elements: Element...)
```
### insert
Inserts new elements into the OrderedMultiSet. 
```swift
public func insert(elements: Array<Element>)
```
### remove
Removes elements from the OrderedMultiSet. 
```swift
public func remove(elements: Element...) -> OrderedMultiSet<Element>?
```
### remove
Removes elements from the OrderedMultiSet. 
```swift
public func remove(elements: Array<Element>) -> OrderedMultiSet<Element>?
```
### removeAll
Remove all nodes from the tree. 
```swift
public func removeAll()
```
### intersect
Return a new set with elements common to this set and a finite sequence of Sets. 
```swift
public func intersect(sets: OrderedMultiSet<Element>...) -> OrderedMultiSet<Element>
```
### intersect
Return a new set with elements common to this set and a finite sequence of Sets. 
```swift
public func intersect(sets: Array<OrderedMultiSet<Element>>) -> OrderedMultiSet<Element>
```
### intersectInPlace
Insert elements of a finite sequence of Sets. 
```swift
public func intersectInPlace(sets: OrderedMultiSet<Element>...)
```
### intersectInPlace
Remove any elements of this set that aren't also in a finite sequence of Sets. 
```swift
public func intersectInPlace(sets: Array<OrderedMultiSet<Element>>)
```
### union
Return a new Set with items in both this set and a finite sequence of Sets. 
```swift
public func union(sets: OrderedMultiSet<Element>...) -> OrderedMultiSet<Element>
```
### union
Return a new Set with items in both this set and a finite sequence of Sets. 
```swift
public func union(sets: Array<OrderedMultiSet<Element>>) -> OrderedMultiSet<Element>
```
### unionInPlace
Return a new Set with items in both this set and a finite sequence of Sets. 
```swift
public func unionInPlace(sets: OrderedMultiSet<Element>...)
```
### unionInPlace
Insert elements of a finite sequence of Sets. 
```swift
public func unionInPlace(sets: Array<OrderedMultiSet<Element>>)
```
### subtract
Return a new set with elements in this set that do not occur in a finite sequence of Sets. 
```swift
public func subtract(sets: OrderedMultiSet<Element>...) -> OrderedMultiSet<Element>
```
### subtract
Return a new set with elements in this set that do not occur in a finite sequence of Sets. 
```swift
public func subtract(sets: Array<OrderedMultiSet<Element>>) -> OrderedMultiSet<Element>
```
### subtractInPlace
Remove all elements in the set that occur in a finite sequence of Sets. 
```swift
public func subtractInPlace(sets: OrderedMultiSet<Element>...)
```
### subtractInPlace
Remove all elements in the set that occur in a finite sequence of Sets. 
```swift
public func subtractInPlace(sets: Array<OrderedMultiSet<Element>>)
```
### exclusiveOr
Return a new set with elements that are either in the set or a finite sequence but do not occur in both. 
```swift
public func exclusiveOr(sets: OrderedMultiSet<Element>...) -> OrderedMultiSet<Element>
```
### exclusiveOr
Return a new set with elements that are either in the set or a finite sequence but do not occur in both. 
```swift
public func exclusiveOr(var sets: Array<OrderedMultiSet<Element>>) -> OrderedMultiSet<Element>
```
### exclusiveOrInPlace
For each element of a finite sequence, remove it from the set if it is a  common element, otherwise add it to the set. Repeated elements of the sequence will be  ignored. 
```swift
public func exclusiveOrInPlace(sets: OrderedMultiSet<Element>...)
```
### exclusiveOrInPlace
For each element of a finite sequence, remove it from the set if it is a  common element, otherwise add it to the set. Repeated elements of the sequence will be  ignored. 
```swift
public func exclusiveOrInPlace(sets: Array<OrderedMultiSet<Element>>)
```
### isDisjointWith
Returns true if no elements in the set are in a finite sequence of Sets. 
```swift
public func isDisjointWith(sets: OrderedMultiSet<Element>...) -> Bool
```
### isDisjointWith
Returns true if no elements in the set are in a finite sequence of Sets. 
```swift
public func isDisjointWith(var sets: Array<OrderedMultiSet<Element>>) -> Bool
```
### isSubsetOf
Returns true if the set is a subset of a finite sequence as a Set. 
```swift
public func isSubsetOf(set: OrderedMultiSet<Element>) -> Bool
```
### isStrictSubsetOf
Returns true if the set is a subset of a finite sequence as a Set but not equal. 
```swift
public func isStrictSubsetOf(set: OrderedMultiSet<Element>) -> Bool
```
### isSupersetOf
Returns true if the set is a superset of a finite sequence as a Set. 
```swift
public func isSupersetOf(set: OrderedMultiSet<Element>) -> Bool
```
### isStrictSupersetOf
Returns true if the set is a superset of a finite sequence as a Set but not equal. 
```swift
public func isStrictSupersetOf(set: OrderedMultiSet<Element>) -> Bool
```
