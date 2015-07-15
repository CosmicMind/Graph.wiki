### * Copyright (C) 2015 GraphKit, Inc. <http://graphkit.io> and other GraphKit contributors.
* * This program is free software: you can redistribute it and/or modify * it under the terms of the GNU Affero General Public License as published * by the Free Software Foundation, either version 3 of the License, or * (at your option) any later version. * * This program is distributed in the hope that it will be useful, * but WITHOUT ANY WARRANTY; without even the implied warranty of * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the * GNU Affero General Public License for more details. * * You should have received a copy of the GNU Affero General Public License * along with this program located at the root of the software package * in a file called LICENSE.  If not, see <http://www.gnu.org/licenses/>.  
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
