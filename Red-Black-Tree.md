### Overview

A **red-black tree** is a Binary Search Tree that uses a color property, which can either be **red** or **black**, to ensure the internal storage is **approximately balanced** in order to guarantee that basic dynamic-set operations take O(logn) time in the worst case.

GraphKit augments the red-black tree to include an **order statistic**, which allows for **contiguous** index access like an Array data structure. Contiguous indices allow for a known key-set when node keys may be completely sparse.

## Generics

A RedBlackTree uses generics, which allows for dynamic key-type and value-type. 

```swift
RedBlackTree<Key, Value>
```

## Creating a Red-Black Tree

There are two initializers for a red-black tree, one offers unique key values, the other allows for duplicate key values within the tree. By default, the key values are not unique. Below is an example of a RedBlackTree that has a key-type of Int and a value-type of String. 

```swift
let rb1: RedBlackTree<Int, String> = RedBlackTree<Int, String>()

let rb2: RedBlackTree<Int, String> = RedBlackTree<Int, String>(unique: true) 
```

## Insert a New Red-Black Node

A **red-black node** is inserted in the tree using a key / value pair.

```swift
// user id index for user objects

struct User {
    var username: String?
}

let rbtree: RedBlackTree<String, User>  = RedBlackTree<String, User>()

var u1: User = User()
u1.username = "michaelray"

rbtree.insert(u1.username!, value: u1)

var u2: User = User()
u2.username = "jenn88"

rbtree.insert(u2.username!, value: u2)

for user in rbtree {
    if "daniel" == user!.username {
        println(user!.username)
    }
}

 A **key** may be any type. Based on the type of key index, different features are available. For example, using a key of type String allows for dictionary style access. 

```swift
rbtree["name"] = "Daniel"

println(rbtree["name"])
```










Well what's the benefit that a red-black tree offers? A red-black tree offers order to the key values based on lowest to greatest key index value. So let's expand on the above example. Let's use a tree to search alphabetically for User objects by username. The structure then looks like:

```swift
RedBlackTree<Username, User>
```

and may be used like this:

```swift
struct User {
	var username: String?
}

let rbtree: RedBlackTree<String, User>  = RedBlackTree<String, User>()

var u1: User = User()
u1.username = "daniel"

rbtree.insert(u1.username!, value: u1)

var u2: User = User()
u2.username = "eve"

rbtree.insert(u2.username!, value: u2)

for user in rbtree {
	if "daniel" == user!.username {
		println(user!.username)
	}
}
```

When searching through the users for "daniel", the names are already sorted alphabetically, allowing a large list to be searched with better performance. For example, to split the search time in half, you can divide the list into half by comparing the middle index value with the value 