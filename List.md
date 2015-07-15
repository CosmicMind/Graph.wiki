### * Copyright (C) 2015 GraphKit, Inc. <http://graphkit.io> and other GraphKit contributors.

```swift
public class List<Element> : Printable, SequenceType
```
### internalDescription

```swift
internal var internalDescription: String
```
### description

```swift
public var description: String
```
### front

```swift
public var front: Element?
```
### back

```swift
public var back: Element?
```
### cursor

```swift
public var cursor: Element?
```
### next

```swift
public var next: Element?
```
### previous

```swift
public var previous: Element?
```
### isEmpty

```swift
public var isEmpty: Bool
```
### cursorAtBack

```swift
public var cursorAtBack: Bool
```
### cursorAtFront

```swift
public var cursorAtFront: Bool
```
### init

```swift
public init()
```
### generate

```swift
public func generate() -> Generator
```
### removeAll

```swift
public func removeAll()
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
### removeAtBack

```swift
public func removeAtBack() -> Element?
```
### cursorToFront

```swift
public func cursorToFront()
```
### cursorToBack

```swift
public func cursorToBack()
```
### insertBeforeCursor

```swift
public func insertBeforeCursor(element: Element?)
```
### insertAfterCursor

```swift
public func insertAfterCursor(element: Element?)
```
### removeAtCursor

```swift
public func removeAtCursor() -> Element?
```
### reset

```swift
private func reset()
```
