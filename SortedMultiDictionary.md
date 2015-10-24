### description

```swiftpublic var description: String```

### first

```swiftpublic var first: (key: Key, value: Value?)?```

### last

```swiftpublic var last: (key: Key, value: Value?)?```

### isEmpty

```swiftpublic var isEmpty: Bool```

### startIndex

```swiftpublic var startIndex: Int```

### endIndex

```swiftpublic var endIndex: Int```

### keys

```swiftpublic var keys: SortedMultiDictionary.SortedKey```

### values

```swiftpublic var values: SortedMultiDictionary.SortedValue```

### init

```swiftpublic override init()```

### init

```swiftpublic convenience init(elements: (Key, Value?)...)```

### init

```swiftpublic convenience init(elements: Array<(Key, Value?)>)```

### operator [key 1...key n]

```swiftpublic subscript(key: Key) -> Value?```

### operator [0...count - 1]

```swiftpublic subscript(index: Int) -> (key: Key, value: Value?)```

### indexOf

```swiftpublic func indexOf(key: Key) -> Int```

### countOf

```swiftpublic override func countOf(keys: Key...) -> Int```

### countOf

```swiftpublic override func countOf(keys: Array<Key>) -> Int```

### insert

```swiftpublic func insert(key: Key, value: Value?) -> Bool```

### insert

```swiftpublic func insert(elements: (Key, Value?)...)```

### insert

```swiftpublic func insert(elements: Array<(Key, Value?)>)```

### removeValueForKeys

```swiftpublic func removeValueForKeys(keys: Key...) -> SortedMultiDictionary<Key, Value>?```

### removeValueForKeys

```swiftpublic func removeValueForKeys(keys: Array<Key>) -> SortedMultiDictionary<Key, Value>?```

### removeAll

```swiftpublic func removeAll()```

### updateValue

```swiftpublic func updateValue(value: Value?, forKey: Key)```

### findValueForKey

```swiftpublic func findValueForKey(key: Key) -> Value?```

### search

```swiftpublic func search(keys: Key...) -> SortedMultiDictionary.SortedSearch```

### search

```swiftpublic func search(keys: Array<Key>) -> SortedMultiDictionary.SortedSearch```

### traverse

```swiftinternal func traverse(key: Key, node: SortedMultiDictionary.SortedNode, inout dict: SortedMultiDictionary.SortedSearch)```

