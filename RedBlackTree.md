### Overview

A **red-black tree** is a Binary Search Tree that uses a color property, which can either be **red** or **black**, to ensure the internal storage is **approximately balanced** in order to guarantee that basic dynamic-set operations take O(logn) time in the worst case.

GraphKit augments the red-black tree to include an **order statistic**, which allows for **contiguous** index access like an Array data structure. Contiguous indices allow for a known key-set when node keys may be completely sparse.

### Generics

A RedBlackTree uses generics, which allows for dynamic key-type and value-type. 

```swift
RedBlackTree<Key, Value>
```

### Creating a Red-Black Tree

There are two initializers for a red-black tree, one offers unique key values, the other allows for duplicate key values within the tree. By default, the key values are not unique. Below is an example of a RedBlackTree that has a key-type of Int and a value-type of String. 

```swift
let rb1: RedBlackTree<Int, String> = RedBlackTree<Int, String>()

let rb2: RedBlackTree<Int, String> = RedBlackTree<Int, String>(unique: true) 
```

### Insert a New Red-Black Node

A **red-black node** is inserted in the tree using a key / value pair. A **key** may be any type. For example:

```swift
rbtree.insert(123, value: "daniel")
```

Different key types allow for insertion in different ways. When a String key type is used, the insert method or dictionary style insertion is possible:

```swift
rbtree.insert("daniel", value: 123)

rbtree["daniel"] = 123
```

If the RedBlackTree.unique boolean is false, then additional objects with the same key may be inserted. 

```swift
rbtree.insert("daniel", value: ["username": "dan88", "age": 32])

rbtree.insert("daniel", value: ["username": "gizooow", "age": 25])
```

### Remove a Red-Black Node

To remove a node, use the remove method and pass in the key to remove.

```swift
rbtree.remove(123)

rbtree.remove("daniel")
```

If the RedBlackTree.unique boolean is false, then all keys with the same value are removed. 

### Find a Red-Black Node

The find method returns the first key match in a unique and non-unique key set. 

```swift
var u3: User? = rbtree.find(123)
```

For more advanced search features, there are two subclasses of the RedBlackTree: [Tree](https://github.com/GraphKit/GraphKit/wiki/Tree) and [MultiTree](https://github.com/GraphKit/GraphKit/wiki/Multi-Tree).

### Remove All

The removeAll method removes all stored key / value pairs from the RedBlackTree.

```swift
rbtree.removeAll()
```

### First

The first property always points to the value where the key property is lowest from all keys in the RedBlackTree.

```swift
rbtree.insert(21, value: "orange")
rbtree.insert(7, value: "banana")
rbtree.insert(15, value: "pear")

println(rbtree.first) // output: "banana"
```

### Last

The last property always points to the value where the key property is highest from all keys in the RedBlackTree.

```swift
rbtree.insert(21, value: "orange")
rbtree.insert(7, value: "banana")
rbtree.insert(15, value: "pear")

println(rbtree.last) // output: "orange"
```

### Empty

The empty property is a boolean check of whether the RedBlackTree has any nodes or not. 

```swift
rbtree.insert(21, value: "orange")
println(rbtree.empty) // output: false
```

### Count

The count property is the total number of nodes in a RedBlackTree.

```swift
rbtree.insert(21, value: "orange")
rbtree.insert(7, value: "banana")
rbtree.insert(15, value: "pear")

println(rbtree.count) // output: 3
```