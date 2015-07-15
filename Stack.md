### A Stack is a first-in, last-out (FILO) data structure. A Stack is an
excellent data structure for working with the most current data coming in. The following Stack implementation is backed by a List data structure.  
```swift
public class Stack<Element> : Printable, SequenceType
```
### count
Total number of items in the Stack. 
```swift
public var count: Int
```
### top
Get the latest element at the top of the Stack and do not remove it. 
```swift
public var top: Element?
```
### isEmpty
A boolean of whether the Stack is empty. 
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
### push
Insert a new element at the top of the Stack. 
```swift
public func push(element: Element?)
```
### pop
Get the latest element at the top of the Stack and remove it from the Stack. 
```swift
public func pop() -> Element?
```
### removeAll
Remove all elements from the Stack. 
```swift
public func removeAll()
```
