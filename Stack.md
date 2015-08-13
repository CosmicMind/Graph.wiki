### removeAll
Remove all elements from the Stack. 
```swift
public func removeAll()
```
### pop
Get the latest element at the top of  the Stack and remove it from the  Stack. 
```swift
public func pop() -> Element?
```
### push
Insert a new element at the top of the Stack. 
```swift
public func push(element: Element)
```
### generate
Conforms to the SequenceType Protocol. Returns  the next value in the sequence of nodes. 
```swift
public func generate() -> Stack.Generator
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
A boolean of whether the Stack is empty. 
```swift
public var isEmpty: Bool
```
### top
Get the latest element at the top  of the Stack and do not remove  it. 
```swift
public var top: Element?
```
### count
Total number of items in the Stack. 
```swift
public var count: Int
```
