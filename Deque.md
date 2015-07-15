### A Deque is a combination between a Stack and Queue. It allows for

```swift
public class Deque<Element> : Printable, SequenceType
```
### count

```swift
public var count: Int
```
### front

```swift
public var front: Element?
```
### back

```swift
public var back: Element?
```
### isEmpty

```swift
public var isEmpty: Bool
```
### description

```swift
public var description: String
```
### init

```swift
public init()
```
### generate

```swift
public func generate() -> Generator
```
### insertAtFront

```swift
public func insertAtFront(element: Element?)
```
### removeAtFront

```swift
public func removeAtFront() -> Element?
```
### insertAtBack

```swift
public func insertAtBack(element: Element?)
```
### Get the element at the back of the Deque

```swift
public func removeAtBack() -> Element?
```
### removeAll

```swift
public func removeAll()
```
