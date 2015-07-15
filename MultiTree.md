### * Copyright (C) 2015 GraphKit, Inc. <http://graphkit.io> and other GraphKit contributors.
* * This program is free software: you can redistribute it and/or modify * it under the terms of the GNU Affero General Public License as published * by the Free Software Foundation, either version 3 of the License, or * (at your option) any later version. * * This program is distributed in the hope that it will be useful, * but WITHOUT ANY WARRANTY; without even the implied warranty of * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the * GNU Affero General Public License for more details. * * You should have received a copy of the GNU Affero General Public License * along with this program located at the root of the software package * in a file called LICENSE.  If not, see <http://www.gnu.org/licenses/>.  
```swift
public class MultiTree<Key : Comparable, Value> : RedBlackTree<Key, Value>
```
### description
Conforms to the Printable Protocol. Outputs the data in the MultiTree in a readable format. 
```swift
public override var description: String
```
### init
Constructor 
```swift
public override init()
```
### search
Accepts a paramter list of keys and returns a subset Tree with the indicated values if they exist. 
```swift
public func search(keys: Key...) -> TreeType
```
### search
Accepts an array of keys and returns a subset Tree with the indicated values if they exist. 
```swift
public func search(array: Array<Key>) -> TreeType
```
### subtree
Traverses the Tree and looking for a key value. This is used for internal search. 
```swift
internal func subtree(key: Key, node: NodeType, inout tree: TreeType)
```
