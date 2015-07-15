### * Copyright (C) 2015 GraphKit, Inc. <http://graphkit.io> and other GraphKit contributors.

```swift
public class OrderedMultiSet<Element : Comparable> : Probability<Element>, CollectionType, Comparable, Equatable, Printable
```
### description

```swift
public var description: String
```
### first

```swift
public var first: Element?
```
### last

```swift
public var last: Element?
```
### isEmpty

```swift
public var isEmpty: Bool
```
### startIndex

```swift
public var startIndex: Int
```
### endIndex

```swift
public var endIndex: Int
```
### init

```swift
public override init()
```
### init

```swift
public convenience init(members: Element...)
```
### init

```swift
public convenience init(members: Array<Element>)
```
### generate

```swift
public func generate() -> Generator
```
### operator [0...count - 1]

```swift
public subscript(index: Int) -> Element
```
### countOf

```swift
public override func countOf(members: Element...) -> Int
```
### countOf

```swift
public override func countOf(members: Array<Element>) -> Int
```
### insert

```swift
public func insert(members: Element...)
```
### insert

```swift
public func insert(members: Array<Element>)
```
### remove

```swift
public func remove(members: Element...)
```
### remove

```swift
public func remove(members: Array<Element>)
```
### removeAll

```swift
public func removeAll()
```
### isDisjointWith

```swift
public func isDisjointWith(sets: SetType...) -> Bool
```
### isDisjointWith

```swift
public func isDisjointWith(sets: Array<SetType>) -> Bool
```
### subtract

```swift
public func subtract(sets: SetType...) -> SetType
```
### subtract

```swift
public func subtract(sets: Array<SetType>) -> SetType
```
### subtractInPlace

```swift
public func subtractInPlace(sets: SetType...)
```
### subtractInPlace

```swift
public func subtractInPlace(sets: Array<SetType>)
```
### intersect

```swift
public func intersect(sets: SetType...) -> SetType
```
### intersect

```swift
public func intersect(sets: Array<SetType>) -> SetType
```
### intersectInPlace

```swift
public func intersectInPlace(sets: SetType...)
```
### intersectInPlace

```swift
public func intersectInPlace(sets: Array<SetType>)
```
### union

```swift
public func union(sets: SetType...) -> SetType
```
### union

```swift
public func union(sets: Array<SetType>) -> SetType
```
### unionInPlace

```swift
public func unionInPlace(sets: SetType...)
```
### unionInPlace

```swift
public func unionInPlace(sets: Array<SetType>)
```
### isSubsetOf

```swift
public func isSubsetOf(set: SetType) -> Bool
```
### isSupersetOf

```swift
public func isSupersetOf(set: SetType) -> Bool
```
### isStrictSubsetOf

```swift
public func isStrictSubsetOf(set: SetType) -> Bool
```
### isStrictSupersetOf

```swift
public func isStrictSupersetOf(set: SetType) -> Bool
```
