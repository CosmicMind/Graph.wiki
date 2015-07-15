### A Queue is a first-in, first-out (FIFO) data structure that is excellent for
incoming data that may need to be temporarily cached and used in the order it entered. The following Queue implementation is backed by a List data structure.  
```swift
public class Queue<Element> : Printable, SequenceType
```
### count
Total number of items in the Queue. 
```swift
public var count: Int
```
### peek
Get the element at the front of the Queue, and do not remove it. 
```swift
public var peek: Element?
```
### isEmpty
A boolean of whether the Queue is empty. 
```swift
public var isEmpty: Bool
```
### description
Conforms to the Printable Protocol. 
```swift
public var description: String
```
### init
Constructor 
```swift
public init()
```
### generate
Conforms to the SequenceType Protocol. Returns the next value in the sequence of nodes. 
```swift
public func generate() -> Generator
```
### enqueue
Insert a new element at the back of the Queue. 
```swift
public func enqueue(element: Element?)
```
### dequeue
Get and remove the element at the front of the Queue. 
```swift
public func dequeue() -> Element?
```
### removeAll
Remove all elements from the Queue. 
```swift
public func removeAll()
```
