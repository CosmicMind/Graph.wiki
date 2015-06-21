## Overview

A **queue** is a container of objects that are inserted and removed based on the **first-in** **first-out** principal. Objects may be inserted at anytime, but only the oldest object, first inserted, may be removed at anytime. The following Queue implementation is backed by a [List](https://github.com/GraphKit/GraphKit/wiki/List) data structure.

## Generics

A queue uses generics, which allows it to store any data type.

```swift
Queue<T>
```

## Creating a Queue

```swift
let queue: Queue<Int> = Queue<Int>()
```

## Enqueue

The enqueue method inserts new values at the back of the Queue.

```swift
queue.enqueue(1)
queue.enqueue(2)
queue.enqueue(3)
```

## Peek

The peek property returns the value at the front, or oldest item, in the Queue. Unlike the dequeue method, the peek property does not remove the item from the Queue. 

```swift
stack.push(88)
stack.push(5)
stack.push(3)

var x: Int = stack.top
print(x) // output: 3
```

## Pop

The pop method returns the value at the top and removes that values from the Stack. 

```swift
stack.push(7)
stack.push(3)
stack.push(5)

print(stack.count) // output: 3

var x: Int = stack.pop()
var y: Int = stack.pop()

print(stack.count) // output: 1
print(x) // output: 5
print(y) // output: 3
```

## Count

The count property returns the total number of items in the Stack

```swift
stack.push(3)

print(stack.count) // output: 1
```

## Empty

The empty property is a boolean check if any items are in the Stack.

```swift
stack.push(3)

print(stack.empty) // output: false
```

## Remove All

The removeAll method clears the Stack of all the items it holds. 

```swift
stack.push(3)

print(stack.count) // output: 1

stack.removeAll()

print(stack.count) // output: 0
```