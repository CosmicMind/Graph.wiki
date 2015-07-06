### Overview

An **Entity** is a node class that represents a **person**, **place**, or **thing** -- noun, which is used in conjunction with other node classes -- [Action](https://github.com/GraphKit/swift/wiki/Action) and [Bond](https://github.com/GraphKit/swift/wiki/Bond) -- and the persistent layer [Graph](https://github.com/GraphKit/swift/wiki/Graph). Each node class serves a different purpose that expands the functionality of GraphKit when working with persisted data. 

An Entity is typically the most used object as it will represent the different elements of your application and environment. For example, if you would like to make a User Entity, it is done through specifying a type in the Entity constructor. 

```swift
let user: Entity = Entity(type: "User")
```

### Properties

The User Entity, which is now referenced by the the user variable is uniquely referenced internally through Graph. It is not yet persisted, as that would require a **save** call by Graph. Before we save our Entity object, let's add some properties to it. 

```swift
user["name"] = "Eve"
user["age"] = 27

let photo = NSBundle.mainBundle().pathForResource("profile", ofType: "jpg")!
user["photo"] = UIImage(contentsOfFile: photo)
```

The above code demonstrates how easy it is to store any property key / value pair, which is not limited to primitive types, such as Strings and Ints, and may include Images and other types of data. To use the property values, there are two approaches: directly accessing the property key / value pairs, or extracting the properties to an external variable through the **properties** property. 

```swift
println(user["name"])

if 21 < user["age"] as! Int {
	// do something
}
```

or, using the properties property: 

```swift
let properties: Tree<String, AnyObject> = user.properties

for value in properties {
	println("value: \(value)")
}

if 21 < properties.find("age") as! Int {
	// do something
}
```

Let's persist the Entity with Graph. 

```swift
let graph: Graph = Graph()

graph.save { (success: Bool, error: NSError?) in 
	// do something
}
```

Saved, the Entity is persisted in CoreData and may be retrieved using Graph. [Graph](https://github.com/GraphKit/swift/wiki/Graph) is a very powerful API and should be read to understand its feature set. It is beyond the scope of this section, so it will not be further discussed here. 

### Groups

In some cases it would be necessary to organize entities of different types into their own group, or set. For example, your application allows a user to store photos, videos, and books. Let's create some instances of these types to highlight the Group concept. 

```swift
let v1: Entity = Entity(type: "Video")
let v2: Entity = Entity(type: "Video")
let v3: Entity = Entity(type: "Video")

let p1: Entity = Entity(type: "Photo")
let p2: Entity = Entity(type: "Photo")
let p3: Entity = Entity(type: "Photo")

let b1: Entity = Entity(type: "Book")
let b2: Entity = Entity(type: "Book")
let b3: Entity = Entity(type: "Book")
```

Your application offers a feature where a user may place items into a Favourites group. It is possible to set a property value of *favourite*