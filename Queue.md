### A Queue is a first-in, first-out (FIFO) data structure that is excellent for

```swift
public class Queue<Element> : Printable, SequenceType
```
### count

```swift
public var count: Int
```
### peek

```swift
public var peek: Element?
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
### enqueue

```swift
public func enqueue(element: Element?)
```
### dequeue

```swift
public func dequeue() -> Element?
```
### removeAll

```swift
public func removeAll()
```
