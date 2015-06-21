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

### Insert At Front

The insertAtFront method inserts new values at the front of the Deque.

```swift
deque.insertAtFront(1)
deque.insertAtFront(2)
deque.insertAtFront(3)
```

### Front

The front property returns the value at the front of the Deque. Unlike the removeAtFront method, the front property does not remove the item from the Deque. 

```swift
deque.insertAtFront(88)
deque.insertAtFront(5)
deque.insertAtFront(3)

var x: Int? = deque.front
print(x) // output: 3
```

### Remove At Front

The removeAtFront method returns the item at the front and removes that item from the Deque. 

```swift
deque.insertAtFront(7)
deque.insertAtFront(3)
deque.insertAtFront(5)

print(deque.count) // output: 3

var x: Int? = deque.removeAtFront()
var y: Int? = deque.removeAtFront()

print(deque.count) // output: 1

print(x) // output: 5
print(y) // output: 3
```

### Insert At Back

The insertAtBack method inserts new values at the back of the Deque.

```swift
deque.insertAtBack(1)
deque.insertAtBack(2)
deque.insertAtBack(3)
```

### Back

The back property returns the value at the back of the Deque. Unlike the removeAtBack method, the back property does not remove the item from the Deque. 

```swift
deque.insertAtBack(88)
deque.insertAtBack(5)
deque.insertAtBack(3)

var x: Int? = deque.back
print(x) // output: 3
```

### Remove At Back

The removeAtBack method returns the item at the back and removes that item from the Deque. 

```swift
deque.insertAtBack(7)
deque.insertAtBack(3)
deque.insertAtBack(5)

print(deque.count) // output: 3

var x: Int? = deque.removeAtBack()
var y: Int? = deque.removeAtBack()

print(deque.count) // output: 1

print(x) // output: 5
print(y) // output: 3
```

### Count

The count property returns the total number of items in the Deque.

```swift
deque.insertAtFront(3)
deque.insertAtBack(5)

print(deque.count) // output: 2
```

### Empty

The empty property is a boolean check if any items are in the Deque.

```swift
deque.insertAtBack(3)
deque.insertAtBack(5)

print(deque.empty) // output: false
```

### Remove All

The removeAll method clears the Deque of all the items it holds. 

```swift
deque.insertAtFront(3)
deque.insertAtBack(7)

print(deque.count) // output: 2

deque.removeAll()

print(deque.count) // output: 0
```