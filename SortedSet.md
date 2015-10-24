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

public func remove(elements: Element...) -> SortedSet<Element>?

### remove

public func remove(elements: Array<Element>) -> SortedSet<Element>?

### removeAll

public func removeAll()

### intersect

public func intersect(set: SortedSet<Element>) -> SortedSet<Element>

### intersectInPlace

public func intersectInPlace(set: SortedSet<Element>)

### union

public func union(set: SortedSet<Element>) -> SortedSet<Element>

### unionInPlace

public func unionInPlace(set: SortedSet<Element>)

### subtract

public func subtract(set: SortedSet<Element>) -> SortedSet<Element>

### subtractInPlace

public func subtractInPlace(set: SortedSet<Element>)

### exclusiveOr

public func exclusiveOr(set: SortedSet<Element>) -> SortedSet<Element>

### exclusiveOrInPlace

public func exclusiveOrInPlace(set: SortedSet<Element>)

### isDisjointWith

public func isDisjointWith(set: SortedSet<Element>) -> Bool

### isSubsetOf

public func isSubsetOf(set: SortedSet<Element>) -> Bool

### isStrictSubsetOf

public func isStrictSubsetOf(set: SortedSet<Element>) -> Bool

### isSupersetOf

public func isSupersetOf(set: SortedSet<Element>) -> Bool

### isStrictSupersetOf

public func isStrictSupersetOf(set: SortedSet<Element>) -> Bool

