### removeAll
Remove all elements from the Queue. 
```swift
public func removeAll()
```
### dequeue
Get and remove the element at the front  of the Queue. 
```swift
public func dequeue() -> Element?
```
### enqueue
Insert a new element at the back of the Queue. 
```swift
public func enqueue(element: Element)
```
### generate
Conforms to the SequenceType Protocol. Returns  the next value in the sequence of nodes. 
```swift
public func generate() -> Queue.Generator
```
### init
Constructor. 
```swift
public init()
```
### description
Conforms to the Printable Protocol. 
```swift
public var description: String
```
### isEmpty
A boolean of whether the Queue is empty. 
```swift
public var isEmpty: Bool
```
### peek
Get the element at the front of  the Queue, and do not remove it. 
```swift
public var peek: Element?
```
### count
Total number of items in the Queue. 
```swift
public var count: Int
```
