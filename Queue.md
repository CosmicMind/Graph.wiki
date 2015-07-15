### * Copyright (C) 2015 GraphKit, Inc. <http://graphkit.io> and other GraphKit contributors.
* * This program is free software: you can redistribute it and/or modify * it under the terms of the GNU Affero General Public License as published * by the Free Software Foundation, either version 3 of the License, or * (at your option) any later version. * * This program is distributed in the hope that it will be useful, * but WITHOUT ANY WARRANTY; without even the implied warranty of * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the * GNU Affero General Public License for more details. * * You should have received a copy of the GNU Affero General Public License * along with this program located at the root of the software package * in a file called LICENSE.  If not, see <http://www.gnu.org/licenses/>.  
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
