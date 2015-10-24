### description

```swift
public var description: String
```

### first

```swift
public var first: (key: Key, value: Value?)?
```

### last

```swift
public var last: (key: Key, value: Value?)?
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

### keys

```swift
public var keys: SortedMultiDictionary.SortedKey
```

### values

```swift
public var values: SortedMultiDictionary.SortedValue
```

### init

```swift
public override init()
```

### init

```swift
public convenience init(elements: (Key, Value?)...)
```

### init

```swift
public convenience init(elements: Array<(Key, Value?)>)
```

### operator [key 1...key n]

```swift
public subscript(key: Key) -> Value?
```

### operator [0...count - 1]

```swift
public subscript(index: Int) -> (key: Key, value: Value?)
```

### indexOf

```swift
public func indexOf(key: Key) -> Int
```

### countOf

```swift
public override func countOf(keys: Key...) -> Int
```

### countOf

```swift
public override func countOf(keys: Array<Key>) -> Int
```

### insert

```swift
public func insert(key: Key, value: Value?) -> Bool
```

### insert

```swift
public func insert(elements: (Key, Value?)...)
```

### insert

```swift
public func insert(elements: Array<(Key, Value?)>)
```

### removeValueForKeys

```swift
public func removeValueForKeys(keys: Key...) -> SortedMultiDictionary<Key, Value>?
```

### removeValueForKeys

```swift
public func removeValueForKeys(keys: Array<Key>) -> SortedMultiDictionary<Key, Value>?
```

### removeAll

```swift
public func removeAll()
```

### updateValue

```swift
public func updateValue(value: Value?, forKey: Key)
```

### findValueForKey

```swift
public func findValueForKey(key: Key) -> Value?
```

### search

```swift
public func search(keys: Key...) -> SortedMultiDictionary.SortedSearch
```

### search

```swift
public func search(keys: Array<Key>) -> SortedMultiDictionary.SortedSearch
```

### traverse

```swift
internal func traverse(key: Key, node: SortedMultiDictionary.SortedNode, inout dict: SortedMultiDictionary.SortedSearch)
```

