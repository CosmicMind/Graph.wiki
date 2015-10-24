### description

public var description: String

### first

public var first: (key: Key, value: Value?)?

### last

public var last: (key: Key, value: Value?)?

### isEmpty

public var isEmpty: Bool

### startIndex

public var startIndex: Int

### endIndex

public var endIndex: Int

### keys

public var keys: SortedMultiDictionary.SortedKey

### values

public var values: SortedMultiDictionary.SortedValue

### init

public override init()

### init

public convenience init(elements: (Key, Value?)...)

### init

public convenience init(elements: Array<(Key, Value?)>)

### operator [key 1...key n]

public subscript(key: Key) -> Value?

### operator [0...count - 1]

public subscript(index: Int) -> (key: Key, value: Value?)

### indexOf

public func indexOf(key: Key) -> Int

### countOf

public override func countOf(keys: Key...) -> Int

### countOf

public override func countOf(keys: Array<Key>) -> Int

### insert

public func insert(key: Key, value: Value?) -> Bool

### insert

public func insert(elements: (Key, Value?)...)

### insert

public func insert(elements: Array<(Key, Value?)>)

### removeValueForKeys

public func removeValueForKeys(keys: Key...) -> SortedMultiDictionary<Key, Value>?

### removeValueForKeys

public func removeValueForKeys(keys: Array<Key>) -> SortedMultiDictionary<Key, Value>?

### removeAll

public func removeAll()

### updateValue

public func updateValue(value: Value?, forKey: Key)

### findValueForKey

public func findValueForKey(key: Key) -> Value?

### search

public func search(keys: Key...) -> SortedMultiDictionary.SortedSearch

### search

public func search(keys: Array<Key>) -> SortedMultiDictionary.SortedSearch

### traverse

internal func traverse(key: Key, node: SortedMultiDictionary.SortedNode, inout dict: SortedMultiDictionary.SortedSearch)

