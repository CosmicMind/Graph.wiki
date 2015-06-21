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

### pushFront

The pushFront method inserts new values at the front of the Deque.

```swift
deque.pushFront(1)
deque.pushFront(2)
deque.pushFront(3)
```

### Front

The front property returns the value at the front of the Deque. Unlike the popFront method, the front property does not remove the item from the Deque. 

```swift
deque.pushFront(88)
deque.pushFront(5)
deque.pushFront(3)

var x: Int = deque.front
print(x) // output: 3
```

### popFront

The popFront method returns the item at the front and removes that item from the Deque. 

```swift
deque.pushFront(7)
deque.pushFront(3)
deque.pushFront(5)

print(deque.count) // output: 3

var x: Int = deque.popFront()
var y: Int = deque.popFront()

print(deque.count) // output: 1

print(x) // output: 5
print(y) // output: 3
```

### pushFront

The pushFront method inserts new values at the front of the Deque.

```swift
deque.pushFront(1)
deque.pushFront(2)
deque.pushFront(3)
```

### Front

The front property returns the value at the front of the Deque. Unlike the popFront method, the front property does not remove the item from the Deque. 

```swift
deque.pushFront(88)
deque.pushFront(5)
deque.pushFront(3)

var x: Int = deque.front
print(x) // output: 3
```

### popFront

The popFront method returns the item at the front and removes that item from the Deque. 

```swift
deque.pushFront(7)
deque.pushFront(3)
deque.pushFront(5)

print(deque.count) // output: 3

var x: Int = deque.popFront()
var y: Int = deque.popFront()

print(deque.count) // output: 1

print(x) // output: 5
print(y) // output: 3
```

### Count

The count property returns the total number of items in the Deque.

```swift
deque.pushFront(3)
deque.pushBack(5)

print(deque.count) // output: 2
```

### Empty

The empty property is a boolean check if any items are in the Deque.

```swift
deque.pushBack(3)
deque.pushBack(5)

print(deque.empty) // output: false
```

### Remove All

The removeAll method clears the Deque of all the items it holds. 

```swift
deque.pushFront(3)
deque.pushBack(7)

print(deque.count) // output: 2

deque.removeAll()

print(deque.count) // output: 0
```