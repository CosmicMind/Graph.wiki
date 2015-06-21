## Overview

A **stack** is a container of objects that are inserted and removed based on the **first-in** **last-out** principal. Objects may be inserted at anytime, but only the most recent object, last inserted, may be removed at anytime. The following Stack implementation is backed by a [List](https://github.com/GraphKit/GraphKit/wiki/List) data structure.

## Generics

A stack uses generics, which allows it to store any data type.

```swift
Stack<T>
```

## Creating a Stack

```swift
let stack: Stack<Int> = Stack<Int>()
```

## Insert Using Push



```swift
stack.push(1)
stack.push(2)
stack.push(3)
```

## Top

