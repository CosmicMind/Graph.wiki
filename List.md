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

### Insert At Front

The insertAtFront method inserts new values at the front of the List.

```swift
list.insertAtFront(1)
list.insertAtFront(2)
list.insertAtFront(3)
```

### Front

The front property returns the value at the front of the List. Unlike the removeAtFront method, the front property does not remove the item from the List. 

```swift
list.insertAtFront(88)
list.insertAtFront(5)
list.insertAtFront(3)

var x: Int? = list.front
print(x) // output: 3
```

### Remove At Front

The removeAtFront method returns the item at the front and removes that item from the List. 

```swift
list.insertAtFront(7)
list.insertAtFront(3)
list.insertAtFront(5)

print(list.count) // output: 3

var x: Int? = list.removeAtFront()
var y: Int? = list.removeAtFront()

print(list.count) // output: 1

print(x) // output: 5
print(y) // output: 3
```

### Insert At Back

The insertAtBack method inserts new values at the back of the List.

```swift
list.insertAtBack(1)
list.insertAtBack(2)
list.insertAtBack(3)
```

### Back

The back property returns the value at the back of the List. Unlike the removeAtBack method, the back property does not remove the item from the List. 

```swift
list.insertAtBack(88)
list.insertAtBack(5)
list.insertAtBack(3)

var x: Int? = list.back
print(x) // output: 3
```

### Remove At Back

The removeAtBack method returns the item at the back and removes that item from the List. 

```swift
list.insertAtBack(7)
list.insertAtBack(3)
list.insertAtBack(5)

print(list.count) // output: 3

var x: Int? = list.removeAtBack()
var y: Int? = list.removeAtBack()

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
list.insertAtFront(15)
list.insertAtBack(10)

list.cursorToFront()

var x: Int? = list.cursor

print(x) // output: 15
```

### Cursor to Back

The cursorToBack method moves the cursor to the back position of the List.

```swift
list.insertAtFront(15)
list.insertAtBack(10)

list.cursorToBack()

var x: Int? = list.cursor

print(x) // output: 10
```

### Next

The next property returns the item after the cursor and moves the cursor to that position in the List.

```swift
list.insertAtFront(30)
list.insertAtFront(20)
list.insertAtFront(10)

list.cursorToFront()

print(list.cursor) // output: 10
print(list.next) // output: 20
print(list.cursor) // output: 20
```

### Previous

The previous property returns the item before the cursor and moves the cursor to that position in the List.

```swift
list.insertAtFront(30)
list.insertAtFront(20)
list.insertAtFront(10)

list.cursorToBack()

print(list.cursor) // output: 30
print(list.previous) // output: 20
print(list.cursor) // output: 20
```

### Insert Before Cursor

The insertBeforeCursor method inserts a new item before the current cursor position. If the cursor is at the front, then the insertBeforeCursor is effectively the same as insertAtFront.

```swift
list.insertBeforeCursor(22)
```

### Insert After Cursor

The insertAfterCursor method inserts a new item after the current cursor position. If the cursor is at the back, then the insertAfterCursor is effectively the same as insertAtBack.

```swift
list.insertAfterCursor(33)
```

### Remove At Cursor

The removeAtCursor method returns the item at the cursor and removes that item from the List. 

```swift
list.removeAtCursor()
``` 

### Cursor At Front

The cursorAtFront is a boolean check whether the cursor is at the front position or not. 

```swift
list.cursorToFront()
print(list.cursorAtFront) // output: true
```

### Cursor At Back

The cursorAtBack is a boolean check whether the cursor is at the back position or not. 

```swift
list.cursorToBack()
print(list.cursorAtBack) // output: true
```

### Count

The count property returns the total number of items in the List.

```swift
list.insertAtFront(3)
list.insertAtBack(5)

print(list.count) // output: 2
```

### Empty

The empty property is a boolean check if any items are in the List.

```swift
list.insertAtBack(3)
list.insertAtBack(5)

print(list.empty) // output: false
```

### Remove All

The removeAll method clears the List of all the items it holds. 

```swift
list.insertAtFront(3)
list.insertAtBack(7)

print(list.count) // output: 2

list.removeAll()

print(list.count) // output: 0
```