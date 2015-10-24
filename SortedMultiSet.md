### asArray

```swift
public var asArray: Array<Element>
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
public convenience init(elements: Element...)
```

### init

```swift
public convenience init(elements: Array<Element>)
```

### operator [0...count - 1]

```swift
public subscript(index: Int) -> Element
```

### indexOf

```swift
public func indexOf(element: Element) -> Int
```

### contains

```swift
public func contains(elements: Element...) -> Bool
```

### contains

```swift
public func contains(elements: Array<Element>) -> Bool
```

### countOf

```swift
public override func countOf(elements: Element...) -> Int
```

### countOf

```swift
public override func countOf(elements: Array<Element>) -> Int
```

### insert

```swift
public func insert(elements: Element...)
```

### insert

```swift
public func insert(elements: Array<Element>)
```

### remove

```swift
public func remove(elements: Element...) -> SortedMultiSet<Element>?
```

### remove

```swift
public func remove(elements: Array<Element>) -> SortedMultiSet<Element>?
```

### removeAll

```swift
public func removeAll()
```

### intersect

```swift
public func intersect(set: SortedMultiSet<Element>) -> SortedMultiSet<Element>
```

### intersectInPlace

```swift
public func intersectInPlace(set: SortedMultiSet<Element>)
```

### union

```swift
public func union(set: SortedMultiSet<Element>) -> SortedMultiSet<Element>
```

### unionInPlace

```swift
public func unionInPlace(set: SortedMultiSet<Element>)
```

### subtract

```swift
public func subtract(set: SortedMultiSet<Element>) -> SortedMultiSet<Element>
```

### subtractInPlace

```swift
public func subtractInPlace(set: SortedMultiSet<Element>)
```

### exclusiveOr

```swift
public func exclusiveOr(set: SortedMultiSet<Element>) -> SortedMultiSet<Element>
```

### exclusiveOrInPlace

```swift
public func exclusiveOrInPlace(set: SortedMultiSet<Element>)
```

### isDisjointWith

```swift
public func isDisjointWith(set: SortedMultiSet<Element>) -> Bool
```

### isSubsetOf

```swift
public func isSubsetOf(set: SortedMultiSet<Element>) -> Bool
```

### isStrictSubsetOf

```swift
public func isStrictSubsetOf(set: SortedMultiSet<Element>) -> Bool
```

### isSupersetOf

```swift
public func isSupersetOf(set: SortedMultiSet<Element>) -> Bool
```

### isStrictSupersetOf

```swift
public func isStrictSupersetOf(set: SortedMultiSet<Element>) -> Bool
```

