### asArray

```swiftpublic var asArray: Array<Element>```

### description

```swiftpublic var description: String```

### first

```swiftpublic var first: Element?```

### last

```swiftpublic var last: Element?```

### isEmpty

```swiftpublic var isEmpty: Bool```

### startIndex

```swiftpublic var startIndex: Int```

### endIndex

```swiftpublic var endIndex: Int```

### init

```swiftpublic override init()```

### init

```swiftpublic convenience init(elements: Element...)```

### init

```swiftpublic convenience init(elements: Array<Element>)```

### operator [0...count - 1]

```swiftpublic subscript(index: Int) -> Element```

### indexOf

```swiftpublic func indexOf(element: Element) -> Int```

### contains

```swiftpublic func contains(elements: Element...) -> Bool```

### contains

```swiftpublic func contains(elements: Array<Element>) -> Bool```

### countOf

```swiftpublic override func countOf(elements: Element...) -> Int```

### countOf

```swiftpublic override func countOf(elements: Array<Element>) -> Int```

### insert

```swiftpublic func insert(elements: Element...)```

### insert

```swiftpublic func insert(elements: Array<Element>)```

### remove

```swiftpublic func remove(elements: Element...) -> SortedMultiSet<Element>?```

### remove

```swiftpublic func remove(elements: Array<Element>) -> SortedMultiSet<Element>?```

### removeAll

```swiftpublic func removeAll()```

### intersect

```swiftpublic func intersect(set: SortedMultiSet<Element>) -> SortedMultiSet<Element>```

### intersectInPlace

```swiftpublic func intersectInPlace(set: SortedMultiSet<Element>)```

### union

```swiftpublic func union(set: SortedMultiSet<Element>) -> SortedMultiSet<Element>```

### unionInPlace

```swiftpublic func unionInPlace(set: SortedMultiSet<Element>)```

### subtract

```swiftpublic func subtract(set: SortedMultiSet<Element>) -> SortedMultiSet<Element>```

### subtractInPlace

```swiftpublic func subtractInPlace(set: SortedMultiSet<Element>)```

### exclusiveOr

```swiftpublic func exclusiveOr(set: SortedMultiSet<Element>) -> SortedMultiSet<Element>```

### exclusiveOrInPlace

```swiftpublic func exclusiveOrInPlace(set: SortedMultiSet<Element>)```

### isDisjointWith

```swiftpublic func isDisjointWith(set: SortedMultiSet<Element>) -> Bool```

### isSubsetOf

```swiftpublic func isSubsetOf(set: SortedMultiSet<Element>) -> Bool```

### isStrictSubsetOf

```swiftpublic func isStrictSubsetOf(set: SortedMultiSet<Element>) -> Bool```

### isSupersetOf

```swiftpublic func isSupersetOf(set: SortedMultiSet<Element>) -> Bool```

### isStrictSupersetOf

```swiftpublic func isStrictSupersetOf(set: SortedMultiSet<Element>) -> Bool```

