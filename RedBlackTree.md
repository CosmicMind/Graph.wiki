### internalDescription

internal var internalDescription: String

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

### init

public override init()

### init

public init(uniqueKeys: Bool)

### countOf

public override func countOf(keys: Key...) -> Int

### countOf

public override func countOf(keys: Array<Key>) -> Int

### insert

public func insert(key: Key, value: Value?) -> Bool

### insert

public func insert(nodes: (Key, Value?)...)

### insert

public func insert(nodes: Array<(Key, Value?)>)

### removeValueForKeys

public func removeValueForKeys(keys: Key...) -> RedBlackTree<Key, Value>?

### removeValueForKeys

public func removeValueForKeys(keys: Array<Key>) -> RedBlackTree<Key, Value>?

### removeInstanceOfValueForKey

public func removeInstanceOfValueForKey(key: Key) -> Value?

### removeAll

public func removeAll()

### updateValue

public func updateValue(value: Value?, forKey: Key)

### findValueForKey

public func findValueForKey(key: Key) -> Value?

### operator [0...count - 1]

public subscript(index: Int) -> (key: Key, value: Value?)

### operator ["key1"..."keyN"]

public subscript(key: Key) -> Value?

### indexOf

public func indexOf(key: Key) -> Int

### internalInsert

private func internalInsert(key: Key, value: Value?) -> RedBlackNode<Key, Value>

### insertCleanUp

private func insertCleanUp(var z: RedBlackNode<Key, Value>)

### internalRemoveValueForKey

private func internalRemoveValueForKey(key: Key) -> RedBlackNode<Key, Value>

### removeCleanUp

private func removeCleanUp(var x: RedBlackNode<Key, Value>)

### minimum

private func minimum(var x: RedBlackNode<Key, Value>) -> RedBlackNode<Key, Value>

### transplant

private func transplant(u: RedBlackNode<Key, Value>, v: RedBlackNode<Key, Value>)

### leftRotate

private func leftRotate(x: RedBlackNode<Key, Value>)

### rightRotate

private func rightRotate(y: RedBlackNode<Key, Value>)

### internalFindNodeForKey

private func internalFindNodeForKey(key: Key) -> RedBlackNode<Key, Value>

### internalSelect

private func internalSelect(x: RedBlackNode<Key, Value>, order: Int) -> RedBlackNode<Key, Value>

### internalCount

private func internalCount(key: Key, node: RedBlackNode<Key, Value>, inout count: Int)

### internalUpdateValue

private func internalUpdateValue(value: Value?, forKey: Key, node: RedBlackNode<Key, Value>)

### internalOrder

private func internalOrder(var x: RedBlackNode<Key, Value>) -> Int

### validateOrder

private func validateOrder(order: Int)

