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

The cursor property returns the item at its current position in the List. The default position is at the front of the List.

```swift
var x: Int? = list.cursor

### Cursor to Front

The cursorToFront method moves the cursor to the front position of the List.

```swift
list.insertFront(15)
list.insertBack(10)

list.cursorToFront()

var x: Int? = list.cursor

print(x) // output: 15
```

### Cursor to Back

The cursorToBack method moves the cursor to the back position of the List.

```swift
list.insertFront(15)
list.insertBack(10)

list.cursorToBack()

var x: Int? = list.cursor

print(x) // output: 10
```

### Next

The next property returns the item after the cursor and moves the cursor to that position in the List.

```swift
list.insertFront(30)
list.insertFront(20)
list.insertFront(10)

list.cursorToFront()

print(list.cursor) // output: 10
print(list.next) // output: 20
print(list.cursor) // output: 20
```

### Previous

The previous property returns the item before the cursor and moves the cursor to that position in the List.

```swift
list.insertFront(30)
list.insertFront(20)
list.insertFront(10)

list.cursorToBack()

print(list.cursor) // output: 30
print(list.previous) // output: 20
print(list.cursor) // output: 20
```

### Insert Before Cursor

The insertBeforeCursor method inserts a new item before the current cursor position. If the cursor is at the front, then the insertBeforeCursor is effectively the same as insertFront.

```swift
list.insertBeforeCursor(22)
```

### Insert After Cursor

The insertAfterCursor method inserts a new item after the current cursor position. If the cursor is at the back, then the insertAfterCursor is effectively the same as insertBack.

```swift
list.insertAfterCursor(33)
```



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