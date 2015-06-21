### Overview

A **deque**, pronounced "deck", is a [Queue](https://github.com/GraphKit/GraphKit/wiki/Queue) like data structure that supports insertion and deletion of items from both the front and back of the queue, also known as a **double-ended queue**. The following Deque, implementation is backed by a [List](https://github.com/GraphKit/GraphKit/wiki/List) data structure.

### Generics

A Deque uses generics, which allows it to store any data type.

```swift
Deque<T>
```

### Creating a Queue

```swift
let queue: Queue<Int> = Queue<Int>()
```

### Enqueue

The enqueue method inserts new values at the back of the Queue.

```swift
queue.enqueue(1)
queue.enqueue(2)
queue.enqueue(3)
```

### Peek

The peek property returns the value at the front, or oldest item, in the Queue. Unlike the dequeue method, the peek property does not remove the item from the Queue. 

```swift
queue.enqueue(88)
queue.enqueue(5)
queue.enqueue(3)

var x: Int = queue.peek
print(x) // output: 88
```

### Dequeue

The dequeue method returns the item at the front and removes that item from the Queue. 

```swift
queue.enqueue(7)
queue.enqueue(3)
queue.enqueue(5)

print(queue.count) // output: 3

var x: Int = queue.dequeue()
var y: Int = stack.dequeue()

print(queue.count) // output: 1

print(x) // output: 7
print(y) // output: 3
```

### Count

The count property returns the total number of items in the Queue.

```swift
queue.enqueue(3)

print(queue.count) // output: 1
```

### Empty

The empty property is a boolean check if any items are in the Queue.

```swift
queue.enqueue(3)

print(queue.empty) // output: false
```

### Remove All

The removeAll method clears the Queue of all the items it holds. 

```swift
queue.enqueue(3)

print(queue.count) // output: 1

queue.removeAll()

print(queue.count) // output: 0
```