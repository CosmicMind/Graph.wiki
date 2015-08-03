### description
Conforms to the Printable Protocol. Outputs the  data in the OrderedSet in a readable format. 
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
Constructor. 
```swift
public override init()
```
### init
Constructor. 
```swift
public convenience init(members: Element...)
```
### init
Constructor. 
```swift
public convenience init(members: Array<Element>)
```
### generate
Conforms to the SequenceType Protocol. Returns  the next value in the sequence of nodes using  index values [0...n-1]. 
```swift
public func generate() -> Generator
```
### operator [0...count - 1]
Allows array like access of the index.  Items are kept in order, so when iterating  through the items, they are returned in their  ordered form. 
```swift
public subscript(index: Int) -> Element
```
### contains
A boolean check if values exists   in the set. 
```swift
public func contains(members: Element...) -> Bool
```
### contains
A boolean check if an array of values exist   in the set. 
```swift
public func contains(members: Array<Element>) -> Bool
```
### countOf
Conforms to ProbabilityType protocol. 
```swift
public override func countOf(members: Element...) -> Int
```
### countOf
Conforms to ProbabilityType protocol. 
```swift
public override func countOf(members: Array<Element>) -> Int
```
### insert
Inserts new members into the OrderedSet. 
```swift
public func insert(members: Element...)
```
### insert
Inserts new members into the OrderedSet. 
```swift
public func insert(members: Array<Element>)
```
### remove
Removes members from the OrderedSet. 
```swift
public func remove(members: Element...)
```
### remove
Removes members from the OrderedSet. 
```swift
public func remove(members: Array<Element>)
```
### removeAll
Remove all nodes from the tree. 
```swift
public func removeAll()
```
### intersect
Return a new set with elements common to this set and a finite sequence of Sets. 
```swift
public func intersect(sets: OrderedSet<Element>...) -> OrderedSet<Element>
```
### intersect
Return a new set with elements common to this set and a finite sequence of Sets. 
```swift
public func intersect(sets: Array<OrderedSet<Element>>) -> OrderedSet<Element>
```
### intersectInPlace
Insert elements of a finite sequence of Sets. 
```swift
public func intersectInPlace(sets: OrderedSet<Element>...)
```
### intersectInPlace
Remove any members of this set that aren't also in a finite sequence of Sets. 
```swift
public func intersectInPlace(sets: Array<OrderedSet<Element>>)
```
### union
Return a new Set with items in both this set and a finite sequence of Sets. 
```swift
public func union(sets: OrderedSet<Element>...) -> OrderedSet<Element>
```
### union
Return a new Set with items in both this set and a finite sequence of Sets. 
```swift
public func union(sets: Array<OrderedSet<Element>>) -> OrderedSet<Element>
```
### unionInPlace
Return a new Set with items in both this set and a finite sequence of Sets. 
```swift
public func unionInPlace(sets: OrderedSet<Element>...)
```
### unionInPlace
Insert elements of a finite sequence of Sets. 
```swift
public func unionInPlace(sets: Array<OrderedSet<Element>>)
```
### subtract
Return a new set with elements in this set that do not occur in a finite sequence of Sets. 
```swift
public func subtract(sets: OrderedSet<Element>...) -> OrderedSet<Element>
```
### subtract
Return a new set with elements in this set that do not occur in a finite sequence of Sets. 
```swift
public func subtract(sets: Array<OrderedSet<Element>>) -> OrderedSet<Element>
```
### subtractInPlace
Remove all members in the set that occur in a finite sequence of Sets. 
```swift
public func subtractInPlace(sets: OrderedSet<Element>...)
```
### subtractInPlace
Remove all members in the set that occur in a finite sequence of Sets. 
```swift
public func subtractInPlace(sets: Array<OrderedSet<Element>>)
```
### isDisjointWith
Returns true if no members in the set are in a finite sequence of Sets. 
```swift
public func isDisjointWith(sets: OrderedSet<Element>...) -> Bool
```
### isDisjointWith
Returns true if no members in the set are in a finite sequence of Sets. 
```swift
public func isDisjointWith(sets: Array<OrderedSet<Element>>) -> Bool
```
### isSubsetOf
Returns true if the set is a subset of a finite sequence as a Set. 
```swift
public func isSubsetOf(set: OrderedSet<Element>) -> Bool
```
### isStrictSubsetOf
Returns true if the set is a subset of a finite sequence as a Set but not equal. 
```swift
public func isStrictSubsetOf(set: OrderedSet<Element>) -> Bool
```
### isSupersetOf
Returns true if the set is a superset of a finite sequence as a Set. 
```swift
public func isSupersetOf(set: OrderedSet<Element>) -> Bool
```
### isStrictSupersetOf
Returns true if the set is a superset of a finite sequence as a Set but not equal. 
```swift
public func isStrictSupersetOf(set: OrderedSet<Element>) -> Bool
```
