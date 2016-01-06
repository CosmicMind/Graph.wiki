An Entity is a model object that represents a person, place, or thing. For example a user, button, photo, video, or note -- pretty much anything that you would like to objectify. To distinguish between different Entity types, the type property is set upon instantiation of a new Entity object. For Example, creating a User Entity type is as easy as the code below. 

```swift
// Create a User Entity type.
let user: Entity = Entity(type: "User")

// Create a Book Entity type.
let book: Entity = Entity(type: "Book")

// Create a Photo Entity type.
let photo: Entity = Entity(type: "Book")
```

When a new Entity is created, a record in CoreData is made, which provides a unique ID for the object... [Learn more about Entities](https://github.com/CosmicMind/GraphKit/wiki/Entity).