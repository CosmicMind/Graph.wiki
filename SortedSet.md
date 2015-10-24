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
public func remove(elements: Element...) -> SortedSet<Element>?
```

### remove

```swift
public func remove(elements: Array<Element>) -> SortedSet<Element>?
```

### removeAll

```swift
public func removeAll()
```

### intersect

```swift
public func intersect(set: SortedSet<Element>) -> SortedSet<Element>
```

### intersectInPlace

```swift
public func intersectInPlace(set: SortedSet<Element>)
```

### union

```swift
public func union(set: SortedSet<Element>) -> SortedSet<Element>
```

### unionInPlace

```swift
public func unionInPlace(set: SortedSet<Element>)
```

### subtract

```swift
public func subtract(set: SortedSet<Element>) -> SortedSet<Element>
```

### subtractInPlace

```swift
public func subtractInPlace(set: SortedSet<Element>)
```

### exclusiveOr

```swift
public func exclusiveOr(set: SortedSet<Element>) -> SortedSet<Element>
```

### exclusiveOrInPlace

```swift
public func exclusiveOrInPlace(set: SortedSet<Element>)
```

### isDisjointWith

```swift
public func isDisjointWith(set: SortedSet<Element>) -> Bool
```

### isSubsetOf

```swift
public func isSubsetOf(set: SortedSet<Element>) -> Bool
```

### isStrictSubsetOf

```swift
public func isStrictSubsetOf(set: SortedSet<Element>) -> Bool
```

### isSupersetOf

```swift
public func isSupersetOf(set: SortedSet<Element>) -> Bool
```

### isStrictSupersetOf

```swift
public func isStrictSupersetOf(set: SortedSet<Element>) -> Bool
```

