### removeAll
Remove all elements from the Deque. 
```swift
public func removeAll()
```
### removeAtBack
Get the element at the back of the Deque  and remove it. 
```swift
public func removeAtBack() -> Element?
```
### insertAtBack
Insert a new element at the back of the Deque. 
```swift
public func insertAtBack(element: Element)
```
### removeAtFront
Get the element at the front of the Deque  and remove it. 
```swift
public func removeAtFront() -> Element?
```
### insertAtFront
Insert a new element at the front of the Deque. 
```swift
public func insertAtFront(element: Element)
```
### generate
Conforms to the SequenceType Protocol. Returns  the next value in the sequence of nodes. 
```swift
public func generate() -> Deque.Generator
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
A boolean of whether the Deque is empty. 
```swift
public var isEmpty: Bool
```
### back
Get the element at the back of the Deque  and do not remove it. 
```swift
public var back: Element?
```
### front
Get the element at the front of the Deque  and do not remove it. 
```swift
public var front: Element?
```
### count
Total number of items in the Deque. 
```swift
public var count: Int
```
