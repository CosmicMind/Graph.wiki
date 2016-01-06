An Entity is a model object that represents a person, place, or thing. For example a User, Button, Photo, Video, or Note -- pretty much anything that you would like to objectify. To distinguish between different Entity types, the type property is set upon instantiation of a new Entity object. For Example, creating different Entity types is as easy as the code below. 

```swift
// Create a User Entity type.
let user: Entity = Entity(type: "User")

// Create a Book Entity type.
let book: Entity = Entity(type: "Book")

// Create a Photo Entity type.
let photo: Entity = Entity(type: "Photo")
```

When a new Entity is created, a record in CoreData is made, which provides a unique _id_ for the object. The Entity is not yet saved, so discarding an Entity does not create any unnecessary overhead.

## Properties

#### Setting Property Key / Value Pairs

Entity objects may store property values, which are key / value pairs. For example, setting the first name and age of a User. 

```swift
user["firstname"] = "Eve"
user["age"] = 27
```

When working with properties, all keys are of type _String_ and values are of type _AnyObject_. This allows any data type to be saved as a property value. In the above example, the _firstname_ value is of type _String_, and the _age_ value is of type _Int_.
Since the value is of type _AnyObject_, it is easy to store binary data, such as UIImages, or NSData blobs. The following snippet demonstrates this. 

```swift
let path: String = NSBundle.mainBundle().pathForResource("DefaultProfileImage", ofType: "png")!

user["profileImage"] = UIImage(contentsOfFile: path)
```

It is not necessary that all Entity objects of the same type have the same key / value pairs. This is advantageous when an Entity may have a _nil_ value for a key. The purpose of this design is to avoid unnecessary storage of keys that are empty. The following section **Accessing Property Key / Value Pairs** shows how to leverage this feature.

#### Accessing Property Key / Value Pairs

Entity objects utilize optionals when working with properties. It is not necessary that all Entity objects of a given type have all the same property values. This reduces unnecessary overhead and works as a benefit when coding. For example, let’s access the _age_ of a User Entity type. 

```swift
let age: Int? = user["age"] as? Int

if nil != age {
	print("Age: \(age)")
}
```
This statement could be shortened to a cleaner Swift style conditional block by combining the statement. 

```swift
if let age: Int = user["age"] as? Int {
	print("Age: \(age)")
}
```

#### Deleting Property Key / Value Pairs

To delete an Entity property, it is a matter of setting the value to _nil_. Since Entity objects do not store _nil_ values, internally the property is deleted. When the property is accessed, the lack of a value will return _nil_, which then provides the same return value without having to store it, which makes the overall framework more efficient.

Below is an example of deleting the _age_ property for the User Entity. 

```swift
user["age"] = nil
```

#### Iterating Property Key / Value Pairs

To iterate through Entity properties, use the convenience instance property _properties_, which returns a _Dictionary<String, AnyObject>_ instance. Below is an example of iterating through the User Entity type properties.

```swift
for (key, value) in user.properties {
	print("Key: \(key) with Value: \(value)")
}
```

## NodeClass

The Entity Class is part of the _NodeClass_ family, which defines objects used for modelling data. Each _NodeClass_ has a unique numerical value. To test the _NodeClass_ of an Entity, the following code may be used.

```swift
if NodeClass.Entity.rawValue == user.nodeClass {
	// Do something.
}
```

The _NodeClass_ is rarely used, though, it is mentioned to better understand how **Unique Identifiers** are composed within GraphKit.

## Type

Each Entity instance has a _type_ property that defines the collection the Entity instance belongs to. The _type_ property is set when initializing the Entity. For example, below is code that demonstrates how to initialize a User Entity type.

```swift
let user: Entity = Entity(type: "User")

print(user.type) // Output: "User"
```  

## Unique Identifier

Every Entity obtains a unique identifier value that is accessible through the instance _id_ property. The _id_ property is of type _String_ and is composed of the internal Entity _nodeClass_, the Entity _type_, and CoreData internal objectID value. The composition of the _id_ value is primarily to allow GraphKit models to be used in external systems. For the use within GraphKit, the _id_ property is the recommended approach to uniquely identifying objects. As an example, below is code that shows the _id_ value of a User Entity instance.

```swift
print(user.id) // Output: "1Userp9"
```