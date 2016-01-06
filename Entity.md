An Entity is a model object that represents a person, place, or thing. For example a User, Button, Photo, Video, or Note -- pretty much anything that you would like to objectify. To distinguish between different Entity types, the type property is set upon instantiation of a new Entity object. For Example, creating a User Entity type is as easy as the code below. 

```swift
// Create a User Entity type.
let user: Entity = Entity(type: "User")

// Create a Book Entity type.
let book: Entity = Entity(type: "Book")

// Create a Photo Entity type.
let photo: Entity = Entity(type: "Photo")
```

When a new Entity is created, a record in CoreData is made, which provides a unique ID for the object. The Entity is not yet saved, so discarding an Entity does not create any unnecessary overhead.

## Properties

Entity objects may store property values, which are key / value pairs. For example, setting the first name and age of a User. 

```swift
user[“firstname”] = “Eve”
user[“age”] = 27
```

When working with properties, all keys are of type String and values are of type AnyObject. This allows any data type to be saved as a property value. In the above example, the “firstname” value is of type String, and the “age” value is of type Int.
Since the value is of type AnyObject, it is easy to store binary data, such as UIImages, or NSData blobs.