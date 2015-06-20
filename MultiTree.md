### Overview

A powerful data structure that is backed by a [Red-Black Tree](https://github.com/GraphKit/GraphKit/wiki/Red-Black-Tree). MultiTree subclasses GraphKit's implementation of a RedBlackTree data structure, and offers enhanced search features.

## Generics

A MultiTree uses generics, which allows for dynamic key-type and value-type. 

```swift
MultiTree<Key, Value>
```

## Creating a MultiTree

A MultiTree has a single initializer and offers non-unique key storage. Below is an example of a MultiTree that has a key-type of Int and a value-type of String.

```swift
let mtree: MultiTree<Int, String> = MultiTree<Int, String>()
```

## Subscript [index: Int]

MultiTrees use an **order statistic**, which allows for **contiguous** index access like an Array data structure. Contiguous indices allow for a known key-set when node keys may be sparse.

```swift
for var i: Int = 0; i < mtree.count; ++i {
	println("Node Value: \(tree[i])")
}
```

## Insert

An insert operation may be done in a few ways depending on the key type. When using an Int key type, the MultiTree insert method should be used:

```swift
tree.insert(1, value: "Daniel")
```

If the MultiTree has a String key type, the insert method may be used, or dictionary type access may be used:

```swift
tree["daniel"] = ["age": 32]
```

or

```swift
tree.insert("daniel", value: ["age": 32])
```

For non-unique keys, the insert method ensures the key / pair is not overwritten. If the dictionary subscript is used, then it will update the first key match in the tree.

## Update

To update a key / value pairin a MultiTree, use the update method. 

```swift
mtree.update("daniel", value: ["age": 21])
```

If you know the index value, you may update using the index subscript.

```swift
mtree[1] = ["age": 21]
```

When the key type is a String, updates may be done like a Dictionary type.

```swift
mtree["daniel"] = ["age": 21]
```

## Remove

To remove a key / value pair from a Tree, use the remove method. 

```swift
mtree.remove("daniel")
```

## Find

The find method traverses through the MultiTree in search of a key match. If a key is not found, nil is returned. 

```swift
println(mtree.find("daniel")) // output:  ["age": 32]
```
## Search

The search method is used to return a subset Tree of matches to a parameter list or array of key values.

```swift
tree["daniel"] = ["age": 32]
tree["eve"] = ["age": 27]

let friends: Tree = tree.search("daniel", "eve", "jon")
println(friends) // output: Tree(["daniel": ["age": 32]], ["eve": ["age": 27]])
```

or

```swift
let friends: Tree = tree.search(["daniel", "eve", "jon"])
println(friends) // output: Tree(["daniel": ["age": 32]], ["eve": ["age": 27]])
```

## Remove All

The removeAll method removes all stored key / value pairs from the Tree.

```swift
tree.removeAll()
```

## First

The first property always points to the value where the key property is lowest from all keys in the Tree.

```swift
tree.insert(21, value: "orange")
tree.insert(7, value: "banana")
tree.insert(15, value: "pear")

println(tree.first) // output: "banana"
```

## Last

The last property always points to the value where the key property is highest from all keys in the Tree.

```swift
tree.insert(21, value: "orange")
tree.insert(7, value: "banana")
tree.insert(15, value: "pear")

println(tree.last) // output: "orange"
```

## Empty

The empty property is a boolean check of whether the Tree has any nodes or not. 

```swift
tree.insert(21, value: "orange")
println(tree.empty) // output: false
```

## Count

The count property is the total number of nodes in the Tree.

```swift
tree.insert(21, value: "orange")
tree.insert(7, value: "banana")
tree.insert(15, value: "pear")

println(tree.count) // output: 3
```