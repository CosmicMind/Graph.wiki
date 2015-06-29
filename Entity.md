### Overview

An **Entity** is a node class that represents a **person**, **place**, or **thing** -- noun, which is used in conjunction with other node classes -- [Action](https://github.com/GraphKit/swift/wiki/Action) and [Bond](https://github.com/GraphKit/swift/wiki/Bond) -- and the persistent layer [Graph](https://github.com/GraphKit/swift/wiki/Graph). Each node class serves a different purpose that expands the functionality of GraphKit when working with persisted data. 

An Entity is typically the most used object as it will represent the different elements of your application and environment. For example, if you would like to make a User Entity, it is done through specifying a type in the Entity constructor. 

```swift
let user: Entity = Entity(type: "User")
```