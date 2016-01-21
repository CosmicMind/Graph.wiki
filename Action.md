An **Action** is a model object that **forms a relationship between a collection of Entity subjects and a collection of Entity objects**. For example, "Apple Acquired Beats Electronics". The _Acquired_ Action captures the _Company_ Entities in a single relationship that may be used later to ask questions like, "which company acquired Beats Electronics?", or "what companies did Apple acquire?". In code, the following is how this would look.

```swift
let graph: Graph = Graph()

let apple: Entity = Entity(type: "Company")
apple["name"] = "Apple"

let beats: Entity = Entity(type: "Company")
beats["name"] = "Beats Electronics"

let acquired: Action = Action(type: "Acquired")
acquired.addSubject(apple)
acquired.addObject(beats)

graph.save()
```
