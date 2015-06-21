### Overview

A **stack** is a container of objects that are inserted and removed based on the **first-in** **last-out** principal. Objects may be inserted at anytime, but only the most recent object, last inserted, may be removed at anytime. The following Stack implementation is backed by a [List](https://github.com/GraphKit/GraphKit/wiki/List) data structure.

### Generics

A Stack uses generics, which allows it to store any data type.

```swift
Stack<T>
```

### Creating a Stack

```swift
let stack: Stack<Int> = Stack<Int>()
```

### Push

The push method inserts new values at the top of the Stack.

```swift
stack.push(1)
stack.push(2)
stack.push(3)
```

### Top

The top property returns the value at the top, or latest item, in the Stack. Unlike the pop method, the top property does not remove the item from the Stack. 

```swift
stack.push(88)
stack.push(5)
stack.push(3)

var x: Int? = stack.top
print(x) // output: 3
```

### Pop

The pop method returns the item at the top and removes that item from the Stack. 

```swift
stack.push(7)
stack.push(3)
stack.push(5)

print(stack.count) // output: 3

var x: Int? = stack.pop()
var y: Int? = stack.pop()

print(stack.count) // output: 1

print(x) // output: 5
print(y) // output: 3
```

### Count

The count property returns the total number of items in the Stack.

```swift
stack.push(3)

print(stack.count) // output: 1
```

### Empty

The empty property is a boolean check if any items are in the Stack.

```swift
stack.push(3)

print(stack.empty) // output: false
```

### Remove All

The removeAll method clears the Stack of all the items it holds. 

```swift
stack.push(3)

print(stack.count) // output: 1

stack.removeAll()

print(stack.count) // output: 0
```