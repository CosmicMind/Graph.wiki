### Overview

A **list** is the underlying data structure used to implement GraphKit's [Stack](https://github.com/GraphKit/GraphKit/wiki/Stack), [Queue](https://github.com/GraphKit/GraphKit/wiki/Queue), and [Deque](https://github.com/GraphKit/GraphKit/wiki/Deque) data structures. This implementation of a List uses a **doubly-linked list**, which is an advancement of the fundamental **linked-list** data structure. The advantage to a List compared to a Stack, Queue, or Deque, is that with a List it is possible to insert and remove items at a **cursor** position that points to different items in the List.

### Generics

A List uses generics, which allows it to store any data type.

```swift
List<T>
```

### Creating a List

```swift
let list: List<Int> = List<Int>()
```

### Insert Front

The insertFront method inserts new values at the front of the List.

```swift
list.insertFront(1)
list.insertFront(2)
list.insertFront(3)
```

### Front

The front property returns the value at the front of the List. Unlike the removeFront method, the front property does not remove the item from the List. 

```swift
list.insertFront(88)
list.insertFront(5)
list.insertFront(3)

var x: Int? = list.front
print(x) // output: 3
```

### Remove Front

The removeFront method returns the item at the front and removes that item from the List. 

```swift
list.insertFront(7)
list.insertFront(3)
list.insertFront(5)

print(list.count) // output: 3

var x: Int? = list.removeFront()
var y: Int? = list.removeFront()

print(list.count) // output: 1

print(x) // output: 5
print(y) // output: 3
```

### Insert Back

The insertBack method inserts new values at the back of the List.

```swift
list.insertBack(1)
list.insertBack(2)
list.insertBack(3)
```

### Back

The back property returns the value at the back of the List. Unlike the removeBack method, the back property does not remove the item from the List. 

```swift
list.insertBack(88)
list.insertBack(5)
list.insertBack(3)

var x: Int? = list.back
print(x) // output: 3
```

### Remove Back

The removeBack method returns the item at the back and removes that item from the List. 

```swift
list.insertBack(7)
list.insertBack(3)
list.insertBack(5)

print(list.count) // output: 3

var x: Int? = list.removeBack()
var y: Int? = list.removeBack()

print(list.count) // output: 1

print(x) // output: 5
print(y) // output: 3
```

### Cursor

The cursor property returns the item at its current position. 

```swift
var x: Int? = list.cursor


### Count

The count property returns the total number of items in the List.

```swift
list.insertFront(3)
list.insertBack(5)

print(list.count) // output: 2
```

### Empty

The empty property is a boolean check if any items are in the List.

```swift
list.insertBack(3)
list.insertBack(5)

print(list.empty) // output: false
```

### Remove All

The removeAll method clears the List of all the items it holds. 

```swift
list.insertFront(3)
list.insertBack(7)

print(list.count) // output: 2

list.removeAll()

print(list.count) // output: 0
```