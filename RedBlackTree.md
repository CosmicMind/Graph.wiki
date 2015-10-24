### internalDescription

```swiftinternal var internalDescription: String```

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

### init

```swiftpublic override init()```

### init

```swiftpublic init(uniqueKeys: Bool)```

### countOf

```swiftpublic override func countOf(keys: Key...) -> Int```

### countOf

```swiftpublic override func countOf(keys: Array<Key>) -> Int```

### insert

```swiftpublic func insert(key: Key, value: Value?) -> Bool```

### insert

```swiftpublic func insert(nodes: (Key, Value?)...)```

### insert

```swiftpublic func insert(nodes: Array<(Key, Value?)>)```

### removeValueForKeys

```swiftpublic func removeValueForKeys(keys: Key...) -> RedBlackTree<Key, Value>?```

### removeValueForKeys

```swiftpublic func removeValueForKeys(keys: Array<Key>) -> RedBlackTree<Key, Value>?```

### removeInstanceOfValueForKey

```swiftpublic func removeInstanceOfValueForKey(key: Key) -> Value?```

### removeAll

```swiftpublic func removeAll()```

### updateValue

```swiftpublic func updateValue(value: Value?, forKey: Key)```

### findValueForKey

```swiftpublic func findValueForKey(key: Key) -> Value?```

### operator [0...count - 1]

```swiftpublic subscript(index: Int) -> (key: Key, value: Value?)```

### operator ["key1"..."keyN"]

```swiftpublic subscript(key: Key) -> Value?```

### indexOf

```swiftpublic func indexOf(key: Key) -> Int```

### internalInsert

```swiftprivate func internalInsert(key: Key, value: Value?) -> RedBlackNode<Key, Value>```

### insertCleanUp

```swiftprivate func insertCleanUp(var z: RedBlackNode<Key, Value>)```

### internalRemoveValueForKey

```swiftprivate func internalRemoveValueForKey(key: Key) -> RedBlackNode<Key, Value>```

### removeCleanUp

```swiftprivate func removeCleanUp(var x: RedBlackNode<Key, Value>)```

### minimum

```swiftprivate func minimum(var x: RedBlackNode<Key, Value>) -> RedBlackNode<Key, Value>```

### transplant

```swiftprivate func transplant(u: RedBlackNode<Key, Value>, v: RedBlackNode<Key, Value>)```

### leftRotate

```swiftprivate func leftRotate(x: RedBlackNode<Key, Value>)```

### rightRotate

```swiftprivate func rightRotate(y: RedBlackNode<Key, Value>)```

### internalFindNodeForKey

```swiftprivate func internalFindNodeForKey(key: Key) -> RedBlackNode<Key, Value>```

### internalSelect

```swiftprivate func internalSelect(x: RedBlackNode<Key, Value>, order: Int) -> RedBlackNode<Key, Value>```

### internalCount

```swiftprivate func internalCount(key: Key, node: RedBlackNode<Key, Value>, inout count: Int)```

### internalUpdateValue

```swiftprivate func internalUpdateValue(value: Value?, forKey: Key, node: RedBlackNode<Key, Value>)```

### internalOrder

```swiftprivate func internalOrder(var x: RedBlackNode<Key, Value>) -> Int```

### validateOrder

```swiftprivate func validateOrder(order: Int)```

