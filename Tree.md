### Overview

A powerful data structure that is backed by a [Red-Black Tree](https://github.com/GraphKit/GraphKit/wiki/Red-Black-Tree). Tree subclasses GraphKit's implementation of a RedBlackTree data structure, and offers enhanced search features.

## Generics

A Tree uses generics, which allow for dynamic key-type and value-type. 

```swift
Tree<Key, Value>
```

## Creating a Tree

A Tree has a single initializer and offers unique key storage. Below is an example of a Tree that has a key-type of Int and a value-type of String.

```swift
let tree: Tree<Int, String> = Tree<Int, String>()
```

## Order Statistic

An order statistic is an augmentation to the red-black tree, which allows for keys to maintain order using indices like an Array data structure. Access using contiguous indices allows for a known key set when node keys may be completely sparse. 

```swift
for var i: Int = 0; i < tree.count; ++i {
	println("Node Value: \(tree[i])")
}
```

## Insert

An insert operation may be done in a few ways depending on the key type. When using an Int key type, the Tree insert method should be used:

```swift
tree.insert(1, value: "Daniel")
```

If the Tree has a String key type, the insert method may be used, or dictionary type access may be used:

```swift
tree["daniel"] = ["age": 32]
```

or

```swift
tree.insert("daniel", value: ["age": 32])
```

## Update

To update a key / value pair from a Tree, use the update method. 

```swift
tree.update("daniel", value: ["age": 21])
```

If you know the index value, you may update using the index subscript.

```swift
tree[1] = ["age": 21]
```

When the key type is a String, updates may be done like a Dictionary type.

```swift
tree["daniel"] = ["age": 21]
```

## Remove

To remove a key / value pair from a Tree, use the remove method. 

```swift
tree.remove("daniel")
```

## Find

The find method iterates through the Tree in search of a key match. If a key is not found, nil is returned. 

```swift
println(tree.find("daniel")) // output:  ["age": 32]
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