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

A **red-black node** is inserted in the tree using a key / value pair. A **key** may be any type. Based on the type of key index, different features are available. For example, using a key of type String allows for dictionary style access. 

```swift
rbtree["name"] = "Daniel"
```

### Interview Question Username Index

Once I was in an interview and had been asked to solve an interesting problem. I was given a scenario where users would be logging into a chat service, and that when they first enter the chat service, 10 random active users would be ready to chat. 

I initially thought, well I need to store the active users in a way that I can easily work with. I chose a red-black tree. I knew inserting their IDs with a cached copy of their data would avoid requests to a remote resource and may grow nicely as users logged in. All basic operations execute in O(logn) complexity, which means I can insert and search for active users in O(logn). 