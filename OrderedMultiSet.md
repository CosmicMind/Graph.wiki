### * Copyright (C) 2015 GraphKit, Inc. <http://graphkit.io> and other GraphKit contributors.
* * This program is free software: you can redistribute it and/or modify * it under the terms of the GNU Affero General Public License as published * by the Free Software Foundation, either version 3 of the License, or * (at your option) any later version. * * This program is distributed in the hope that it will be useful, * but WITHOUT ANY WARRANTY; without even the implied warranty of * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the * GNU Affero General Public License for more details. * * You should have received a copy of the GNU Affero General Public License * along with this program located at the root of the software package * in a file called LICENSE.  If not, see <http://www.gnu.org/licenses/>.  
```swift
public class OrderedMultiSet<Element : Comparable> : Probability<Element>, CollectionType, Comparable, Equatable, Printable
```
### description
Conforms to the Printable Protocol. Outputs the data in the OrderedMultiSet in a readable format. 
```swift
public var description: String
```
### first
Get the first node value in the tree, this is the first node based on the order of keys where k1 <= k2 <= K3 ... <= Kn 
```swift
public var first: Element?
```
### last
Get the last node value in the tree, this is the last node based on the order of keys where k1 <= k2 <= K3 ... <= Kn 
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
public convenience init(members: Element...)
```
### init
Constructor 
```swift
public convenience init(members: Array<Element>)
```
### generate
Conforms to the SequenceType Protocol. Returns the next value in the sequence of nodes using index values [0...n-1]. 
```swift
public func generate() -> Generator
```
### operator [0...count - 1]
Allows array like access of the index. Items are kept in order, so when iterating through the items, they are returned in their ordered form. 
```swift
public subscript(index: Int) -> Element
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
Inserts new members into the OrderedMultiSet. 
```swift
public func insert(members: Element...)
```
### insert
Inserts new members into the OrderedMultiSet. 
```swift
public func insert(members: Array<Element>)
```
### remove
Removes members from the OrderedMultiSet. 
```swift
public func remove(members: Element...)
```
### remove
Removes members from the OrderedMultiSet. 
```swift
public func remove(members: Array<Element>)
```
### removeAll
Remove all nodes from the tree. 
```swift
public func removeAll()
```
### isDisjointWith
Returns true if no members in the set are in a finite sequence of Sets. 
```swift
public func isDisjointWith(sets: SetType...) -> Bool
```
### isDisjointWith
Returns true if no members in the set are in a finite sequence of Sets. 
```swift
public func isDisjointWith(sets: Array<SetType>) -> Bool
```
### subtract
Return a new set with elements in this set that do not occur in a finite sequence of Sets. 
```swift
public func subtract(sets: SetType...) -> SetType
```
### subtract
Return a new set with elements in this set that do not occur in a finite sequence of Sets. 
```swift
public func subtract(sets: Array<SetType>) -> SetType
```
### subtractInPlace
Remove all members in the set that occur in a finite sequence of Sets. 
```swift
public func subtractInPlace(sets: SetType...)
```
### subtractInPlace
Remove all members in the set that occur in a finite sequence of Sets. 
```swift
public func subtractInPlace(sets: Array<SetType>)
```
### intersect
Return a new set with elements common to this set and a finite sequence of Sets. 
```swift
public func intersect(sets: SetType...) -> SetType
```
### intersect
Return a new set with elements common to this set and a finite sequence of Sets. 
```swift
public func intersect(sets: Array<SetType>) -> SetType
```
### intersectInPlace
Insert elements of a finite sequence of Sets. 
```swift
public func intersectInPlace(sets: SetType...)
```
### intersectInPlace
Remove any members of this set that aren't also in a finite sequence of Sets. 
```swift
public func intersectInPlace(sets: Array<SetType>)
```
### union
Return a new Set with items in both this set and a finite sequence of Sets. 
```swift
public func union(sets: SetType...) -> SetType
```
### union
Return a new Set with items in both this set and a finite sequence of Sets. 
```swift
public func union(sets: Array<SetType>) -> SetType
```
### unionInPlace
Return a new Set with items in both this set and a finite sequence of Sets. 
```swift
public func unionInPlace(sets: SetType...)
```
### unionInPlace
Insert elements of a finite sequence of Sets. 
```swift
public func unionInPlace(sets: Array<SetType>)
```
### isSubsetOf
Returns true if the set is a subset of a finite sequence as a Set. 
```swift
public func isSubsetOf(set: SetType) -> Bool
```
### isSupersetOf
Returns true if the set is a superset of a finite sequence as a Set. 
```swift
public func isSupersetOf(set: SetType) -> Bool
```
### isStrictSubsetOf
Returns true if the set is a subset of a finite sequence as a Set but not equal. 
```swift
public func isStrictSubsetOf(set: SetType) -> Bool
```
### isStrictSupersetOf
Returns true if the set is a superset of a finite sequence as a Set but not equal. 
```swift
public func isStrictSupersetOf(set: SetType) -> Bool
```
