### Overview

A **deque**, usually pronounced "deck", is a [Queue](https://github.com/GraphKit/GraphKit/wiki/Queue) like data structure that supports insertion and deletion of items from both the front and back of the queue, also known as a **double-ended queue**. The following Deque, implementation is backed by a [List](https://github.com/GraphKit/GraphKit/wiki/List) data structure.

### Generics

A Deque uses generics, which allows it to store any data type.

```swift
Deque<T>
```

### Creating a Deque

```swift
let deque: Deque<Int> = Deque<Int>()
```

### InsertFront

The InsertFront method inserts new values at the front of the Deque.

```swift
deque.InsertFront(1)
deque.InsertFront(2)
deque.InsertFront(3)
```

### Front

The front property returns the value at the front of the Deque. Unlike the removeFront method, the front property does not remove the item from the Deque. 

```swift
deque.InsertFront(88)
deque.InsertFront(5)
deque.InsertFront(3)

var x: Int = deque.front
print(x) // output: 3
```

### removeFront

The removeFront method returns the item at the front and removes that item from the Deque. 

```swift
deque.InsertFront(7)
deque.InsertFront(3)
deque.InsertFront(5)

print(deque.count) // output: 3

var x: Int = deque.removeFront()
var y: Int = deque.removeFront()

print(deque.count) // output: 1

print(x) // output: 5
print(y) // output: 3
```

### InsertBack

The InsertBack method inserts new values at the back of the Deque.

```swift
deque.InsertBack(1)
deque.InsertBack(2)
deque.InsertBack(3)
```

### Back

The back property returns the value at the back of the Deque. Unlike the removeBack method, the back property does not remove the item from the Deque. 

```swift
deque.InsertBack(88)
deque.InsertBack(5)
deque.InsertBack(3)

var x: Int = deque.back
print(x) // output: 3
```

### removeBack

The removeBack method returns the item at the back and removes that item from the Deque. 

```swift
deque.InsertBack(7)
deque.InsertBack(3)
deque.InsertBack(5)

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
deque.InsertFront(3)
deque.InsertBack(5)

print(deque.count) // output: 2
```

### Empty

The empty property is a boolean check if any items are in the Deque.

```swift
deque.InsertBack(3)
deque.InsertBack(5)

print(deque.empty) // output: false
```

### Remove All

The removeAll method clears the Deque of all the items it holds. 

```swift
deque.InsertFront(3)
deque.InsertBack(7)

print(deque.count) // output: 2

deque.removeAll()

print(deque.count) // output: 0
```