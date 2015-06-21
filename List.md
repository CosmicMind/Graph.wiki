### Overview

A **list**, is the underlying data structure used to implement GraphKit's [Stack](https://github.com/GraphKit/GraphKit/wiki/Stack), [Queue](https://github.com/GraphKit/GraphKit/wiki/Queue), and [Deque](https://github.com/GraphKit/GraphKit/wiki/Deque) data structures. The implementation of a List is done using a **doubly-linked list** which is an advancement of the fundamental **linked-list** data structure. The advantage to a List compared to the Stack, Queue, and Deque, is that with a List it is possible to insert and remove items at a **cursor** position, which points to different positions in the List.

### Generics

A Deque uses generics, which allows it to store any data type.

```swift
Deque<T>
```

### Creating a Deque

```swift
let deque: Deque<Int> = Deque<Int>()
```

### Insert Front

The insertFront method inserts new values at the front of the Deque.

```swift
deque.insertFront(1)
deque.insertFront(2)
deque.insertFront(3)
```

### Front

The front property returns the value at the front of the Deque. Unlike the removeFront method, the front property does not remove the item from the Deque. 

```swift
deque.insertFront(88)
deque.insertFront(5)
deque.insertFront(3)

var x: Int = deque.front
print(x) // output: 3
```

### Remove Front

The removeFront method returns the item at the front and removes that item from the Deque. 

```swift
deque.insertFront(7)
deque.insertFront(3)
deque.insertFront(5)

print(deque.count) // output: 3

var x: Int = deque.removeFront()
var y: Int = deque.removeFront()

print(deque.count) // output: 1

print(x) // output: 5
print(y) // output: 3
```

### Insert Back

The insertBack method inserts new values at the back of the Deque.

```swift
deque.insertBack(1)
deque.insertBack(2)
deque.insertBack(3)
```

### Back

The back property returns the value at the back of the Deque. Unlike the removeBack method, the back property does not remove the item from the Deque. 

```swift
deque.insertBack(88)
deque.insertBack(5)
deque.insertBack(3)

var x: Int = deque.back
print(x) // output: 3
```

### Remove Back

The removeBack method returns the item at the back and removes that item from the Deque. 

```swift
deque.insertBack(7)
deque.insertBack(3)
deque.insertBack(5)

print(deque.count) // output: 3

var x: Int = deque.removeBack()
var y: Int = deque.removeBack()

print(deque.count) // output: 1

print(x) // output: 5
print(y) // output: 3
```

### Count

The count property returns the total number of items in the Deque.

```swift
deque.insertFront(3)
deque.insertBack(5)

print(deque.count) // output: 2
```

### Empty

The empty property is a boolean check if any items are in the Deque.

```swift
deque.insertBack(3)
deque.insertBack(5)

print(deque.empty) // output: false
```

### Remove All

The removeAll method clears the Deque of all the items it holds. 

```swift
deque.insertFront(3)
deque.insertBack(7)

print(deque.count) // output: 2

deque.removeAll()

print(deque.count) // output: 0
```