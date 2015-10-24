### internalDescription

```swift
internal var internalDescription: String
```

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

### init

```swift
public override init()
```

### init

```swift
public init(uniqueKeys: Bool)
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
public func insert(nodes: (Key, Value?)...)
```

### insert

```swift
public func insert(nodes: Array<(Key, Value?)>)
```

### removeValueForKeys

```swift
public func removeValueForKeys(keys: Key...) -> RedBlackTree<Key, Value>?
```

### removeValueForKeys

```swift
public func removeValueForKeys(keys: Array<Key>) -> RedBlackTree<Key, Value>?
```

### removeInstanceOfValueForKey

```swift
public func removeInstanceOfValueForKey(key: Key) -> Value?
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

### operator [0...count - 1]

```swift
public subscript(index: Int) -> (key: Key, value: Value?)
```

### operator ["key1"..."keyN"]

```swift
public subscript(key: Key) -> Value?
```

### indexOf

```swift
public func indexOf(key: Key) -> Int
```

### internalInsert

```swift
private func internalInsert(key: Key, value: Value?) -> RedBlackNode<Key, Value>
```

### insertCleanUp

```swift
private func insertCleanUp(var z: RedBlackNode<Key, Value>)
```

### internalRemoveValueForKey

```swift
private func internalRemoveValueForKey(key: Key) -> RedBlackNode<Key, Value>
```

### removeCleanUp

```swift
private func removeCleanUp(var x: RedBlackNode<Key, Value>)
```

### minimum

```swift
private func minimum(var x: RedBlackNode<Key, Value>) -> RedBlackNode<Key, Value>
```

### transplant

```swift
private func transplant(u: RedBlackNode<Key, Value>, v: RedBlackNode<Key, Value>)
```

### leftRotate

```swift
private func leftRotate(x: RedBlackNode<Key, Value>)
```

### rightRotate

```swift
private func rightRotate(y: RedBlackNode<Key, Value>)
```

### internalFindNodeForKey

```swift
private func internalFindNodeForKey(key: Key) -> RedBlackNode<Key, Value>
```

### internalSelect

```swift
private func internalSelect(x: RedBlackNode<Key, Value>, order: Int) -> RedBlackNode<Key, Value>
```

### internalCount

```swift
private func internalCount(key: Key, node: RedBlackNode<Key, Value>, inout count: Int)
```

### internalUpdateValue

```swift
private func internalUpdateValue(value: Value?, forKey: Key, node: RedBlackNode<Key, Value>)
```

### internalOrder

```swift
private func internalOrder(var x: RedBlackNode<Key, Value>) -> Int
```

### validateOrder

```swift
private func validateOrder(order: Int)
```

