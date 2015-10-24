### asArray

public var asArray: Array<Element>

### description

public var description: String

### first

public var first: Element?

### last

public var last: Element?

### isEmpty

public var isEmpty: Bool

### startIndex

public var startIndex: Int

### endIndex

public var endIndex: Int

### init

public override init()

### init

public convenience init(elements: Element...)

### init

public convenience init(elements: Array<Element>)

### operator [0...count - 1]

public subscript(index: Int) -> Element

### indexOf

public func indexOf(element: Element) -> Int

### contains

public func contains(elements: Element...) -> Bool

### contains

public func contains(elements: Array<Element>) -> Bool

### countOf

public override func countOf(elements: Element...) -> Int

### countOf

public override func countOf(elements: Array<Element>) -> Int

### insert

public func insert(elements: Element...)

### insert

public func insert(elements: Array<Element>)

### remove

public func remove(elements: Element...) -> SortedMultiSet<Element>?

### remove

public func remove(elements: Array<Element>) -> SortedMultiSet<Element>?

### removeAll

public func removeAll()

### intersect

public func intersect(set: SortedMultiSet<Element>) -> SortedMultiSet<Element>

### intersectInPlace

public func intersectInPlace(set: SortedMultiSet<Element>)

### union

public func union(set: SortedMultiSet<Element>) -> SortedMultiSet<Element>

### unionInPlace

public func unionInPlace(set: SortedMultiSet<Element>)

### subtract

public func subtract(set: SortedMultiSet<Element>) -> SortedMultiSet<Element>

### subtractInPlace

public func subtractInPlace(set: SortedMultiSet<Element>)

### exclusiveOr

public func exclusiveOr(set: SortedMultiSet<Element>) -> SortedMultiSet<Element>

### exclusiveOrInPlace

public func exclusiveOrInPlace(set: SortedMultiSet<Element>)

### isDisjointWith

public func isDisjointWith(set: SortedMultiSet<Element>) -> Bool

### isSubsetOf

public func isSubsetOf(set: SortedMultiSet<Element>) -> Bool

### isStrictSubsetOf

public func isStrictSubsetOf(set: SortedMultiSet<Element>) -> Bool

### isSupersetOf

public func isSupersetOf(set: SortedMultiSet<Element>) -> Bool

### isStrictSupersetOf

public func isStrictSupersetOf(set: SortedMultiSet<Element>) -> Bool

