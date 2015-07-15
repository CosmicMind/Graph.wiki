### A Deque is a combination between a Stack and Queue. It allows for
access of the latest and oldest elements, as well as, allows insertion of elements to be placed at the back or front of the structure. The following Deque implementation is backed by a List structure.  
```swift
public class Deque<Element> : Printable, SequenceType
```
### count
Total number of items in the Deque. 
```swift
public var count: Int
```
### front
Get the element at the front of the Deque and do not remove it. 
```swift
public var front: Element?
```
### back
Get the element at the back of the Deque and do not remove it. 
```swift
public var back: Element?
```
### isEmpty
A boolean of whether the Deque is empty. 
```swift
public var isEmpty: Bool
```
### description
Conforms to the Printable Protocol. 
```swift
public var description: String
```
### init
Constructor. 
```swift
public init()
```
### generate
Conforms to the SequenceType Protocol. Returns the next value in the sequence of nodes. 
```swift
public func generate() -> Generator
```
### insertAtFront
Insert a new element at the front of the Deque. 
```swift
public func insertAtFront(element: Element?)
```
### removeAtFront
Get the element at the front of the Deque and remove it. 
```swift
public func removeAtFront() -> Element?
```
### insertAtBack
Insert a new element at the back of the Deque. 
```swift
public func insertAtBack(element: Element?)
```
### Get the element at the back of the Deque
and remove it. 
```swift
public func removeAtBack() -> Element?
```
### removeAll
Remove all elements from the Deque. 
```swift
public func removeAll()
```
