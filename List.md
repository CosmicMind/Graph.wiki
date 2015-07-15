### * Copyright (C) 2015 GraphKit, Inc. <http://graphkit.io> and other GraphKit contributors.
* * This program is free software: you can redistribute it and/or modify * it under the terms of the GNU Affero General Public License as published * by the Free Software Foundation, either version 3 of the License, or * (at your option) any later version. * * This program is distributed in the hope that it will be useful, * but WITHOUT ANY WARRANTY; without even the implied warranty of * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the * GNU Affero General Public License for more details. * * You should have received a copy of the GNU Affero General Public License * along with this program located at the root of the software package * in a file called LICENSE.  If not, see <http://www.gnu.org/licenses/>.  
```swift
public class List<Element> : Printable, SequenceType
```
### internalDescription
Returns a String with only the node data for all nodes in the List. 
```swift
internal var internalDescription: String
```
### description
Conforms to Printable Protocol. 
```swift
public var description: String
```
### front
Retrieves the data at first node of the List. 
```swift
public var front: Element?
```
### back
Retrieves the element at the back node of teh List. 
```swift
public var back: Element?
```
### cursor
Retrieves the element at the current iterator position in the List. 
```swift
public var cursor: Element?
```
### next
Retrieves the element at the poistion after the current cursor poistion. Also moves the cursor to that node. 
```swift
public var next: Element?
```
### previous
Retrieves the element at the poistion before the current cursor poistion. Also moves the cursor to that node. 
```swift
public var previous: Element?
```
### isEmpty
A boolean of whether the List is empty. 
```swift
public var isEmpty: Bool
```
### cursorAtBack
A boolean of whether the cursor has reached the back of the List. 
```swift
public var cursorAtBack: Bool
```
### cursorAtFront
A boolean of whether the cursor has reached the front of the List. 
```swift
public var cursorAtFront: Bool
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
### removeAll
Removes all nodes from the List. 
```swift
public func removeAll()
```
### insertAtFront
Insert a new element at the front of the List. 
```swift
public func insertAtFront(element: Element?)
```
### removeAtFront
Remove the element at the front of the List and return the element at the poistion. 
```swift
public func removeAtFront() -> Element?
```
### insertAtBack
Insert a new element at the back of the List. 
```swift
public func insertAtBack(element: Element?)
```
### removeAtBack
Remove the element at the back of the List and return the element at the poistion. 
```swift
public func removeAtBack() -> Element?
```
### cursorToFront
Move the cursor to the front of the List. 
```swift
public func cursorToFront()
```
### cursorToBack
Move the cursor to the back of the List. 
```swift
public func cursorToBack()
```
### insertBeforeCursor
Insert a new element before the cursor position. 
```swift
public func insertBeforeCursor(element: Element?)
```
### insertAfterCursor
Insert a new element after the cursor position. 
```swift
public func insertAfterCursor(element: Element?)
```
### removeAtCursor
Removes the element at the cursor position. 
```swift
public func removeAtCursor() -> Element?
```
### reset
Reinitializes pointers to sentinel value. 
```swift
private func reset()
```
