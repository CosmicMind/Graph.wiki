# Tree

### Overview

A powerful data structure that is backed by a RedBlackTree using an Order Statistic. This allows for manipulation and access of the internal nodes as if an Array, while maintaining log(n) performance on all operations. All nodes in a Tree are uniquely keyed.

## Red-Black Tree 

A red-black tree is a Binary Search Tree that uses a color property, which can either be red or black, to ensure the internal storage is approximately balanced. The benefit of the color balance allows insertion, find, and remove operations to have a consistent worst case complexity of log(n).

To construct a Tree<K, V>, where T is generic and may be any Type, use the following syntax:

```swift
// key is type Int
// value is type String
// Tree<K, V>

let tree: Tree<Int, String> = Tree<Int, String>()
```

## Order Statistic

An order statistic is an augmentation to the red-black tree, which allows for keys to maintain order using indices like an Array data structure. Access using contiguous indices allows for a known key set when node keys may be completely sparse. 

```swift
// index access to storage value 
// in order from lowest to greatest

for var i: Int = 0; i < tree.count; ++i {
	println("Node Value: \(tree[i])")
}
```

## Insert

An insert operation may be done in a few ways depending on the key type. When using an Int key type, the Tree insert method should be used:

```swift
// tree.insert(key: K, value: V)

tree.insert(1, value: "Daniel")
```

If the Tree has a String key type, the insert method may be used, or dictionary type access may be used:

```swift
// value is type [String: Int]

tree["daniel"] = ["age": 32]
```

or

```swift
tree.insert("daniel", value: ["age": 32])
```

## Update

To update a key / value pair from a Tree, use the update method. 

```swift
// update(key: K, value: V?)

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
// remove(key: K)

tree.remove("daniel")
```

## Find

The find method iterates through the Tree in search of a key match. If a key is not found, nil is returned. 

```swift
// find(key: K)
// matching key

println(tree.find("daniel")) // output:  ["age": 32]
```
## Search

The search method is used to return a subset Tree of matches to a parameter list or array of key values.

```swift
// parameter list
// search(keys: K...)

tree["daniel"] = ["age": 32]
tree["eve"] = ["age": 27]

let friends: Tree = tree.search("daniel", "eve", "jon")
println(friends) // output: Tree(["daniel": ["age": 32]], ["eve": ["age": 27]])
```

or

```swift
// array list
// search(array: Array<K>)

let friends: Tree = tree.search(["daniel", "eve", "jon"])
println(friends) // output: Tree(["daniel": ["age": 32]], ["eve": ["age": 27]])
```

## Remove All

The removeAll method removes all stored key / value pairs from the Tree.

```swift
// removeAll()

tree.removeAll()
```

## First

The first property always points to the value where the key property is lowest from all keys in the Tree.

```swift
// lowest key value

tree.insert(21, value: "orange")
tree.insert(7, value: "banana")
tree.insert(15, value: "pear")

println(tree.first) // output: "banana"
```

## Last

The last property always points to the value where the key property is highest from all keys in the Tree.

```swift
// highest key value

tree.insert(21, value: "orange")
tree.insert(7, value: "banana")
tree.insert(15, value: "pear")

println(tree.last) // output: "orange"
```

## Empty

The empty property is a boolean check of whether the Tree has any nodes or not. 

```swift
// empty check

tree.insert(21, value: "orange")
println(tree.empty) // output: false
```

## Count

The count property is the total number of nodes in the Tree.

```swift
// total number of nodes

tree.insert(21, value: "orange")
tree.insert(7, value: "banana")
tree.insert(15, value: "pear")

println(tree.count) // output: 3
```