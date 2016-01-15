An **Action** is a model object that **forms a relationship between a collection of Entity subjects and a collection of Entity objects**. For example, "Person Purchased many Books". The _Purchased_ Action captures the _Person_ Entity and _Book_ Entities in a single relationship that may be used later to ask questions like, "what Books has the Person Purchased?", or "Has the Person Purchased a physics Book?". In code, the following is how this would look.

```swift
let graph: Graph = Graph()

let person: Entity = Entity(type: "Person")
let books: Array<Entity> = graph.searchForEntity(types: ["Book"])

let purchased: Action = Action(type: "Purchased")
purchased.addSubject(person)

for book in books {
	purchased.addObject(book)
}

graph.save { (success: Bool, error: NSError?) in
	// Do Something.
}
```
