An Entity is a model object that represents a person, place, or thing. For example a Person, Company, Photo, Video, or Note -- pretty much anything that you would like to objectify. To distinguish between different Entity types, the _type_ instance property is set upon instantiation of a new Entity. For Example, creating different Entity types is as easy as the code below.

```swift
// Create a Person Entity.
let person: Entity = Entity(type: "Person")
person["firstName"] = "Elon"
person["lastName"] = "Musk"

// Create a Company Entity.
let company: Entity = Entity(type: "Company")
company["name"] = "Tesla Motors"
```

## Properties

An Entity may add property key / value pairs that are accessed through the subscript operator. Properties allow for Entities to act like a _Dictionary_ type that stores any amount of data in an easily accessible format. It is not necessary for all Entities of the same type to have the same keys. This is a major advantage, as the Entity becomes schemaless allowing for fast prototyping, and removing the need to migrate models between versions of your application.

#### Setting Property Key / Value Pairs

Entities may store property values, which are key / value pairs. For example, setting the _firstName_ and _age_ of a Person Entity.

```swift
person["firstName"] = "Elon"
person["age"] = 44
```

When working with properties, all keys are of type _String_ and values are of type _AnyObject_. This allows any data type to be saved as a property value. In the above example, the _firstName_ value is of type _String_, and the _age_ value is of type _Int_.

Since the value is of type _AnyObject_, it is easy to store binary data, such as _UIImage_, or _NSData_ types. The following snippet demonstrates this.

```swift
let path: String = NSBundle.mainBundle().pathForResource("ElonMusk", ofType: "png")!
person["image"] = UIImage(contentsOfFile: path)
```

#### Accessing Property Key / Value Pairs

Entities utilize optionals when working with properties. It is not necessary that all Entities of a given type have the same property keys. This reduces unnecessary overhead and works as a benefit when coding. For example, let’s access the _age_ of a Person Entity.

```swift
let age: Int? = person["age"] as? Int

if nil != age {
	print("Age: \(age)")
}
```

This statement could be shortened to a more clean Swift style conditional block by combining the statement.

```swift
if let age: Int = person["age"] as? Int {
	print("Age: \(age)")
}
```

#### Deleting Property Key / Value Pairs

To delete an Entity property, it is a matter of setting the value to _nil_. Since Entities do not store _nil_ values, internally the property is deleted. When the property is accessed, the lack of a value will return _nil_, which then provides the same return value without having to store it, and makes the overall framework more efficient.

Below is an example of deleting the _age_ property for a Person Entity.

```swift
person["age"] = nil
```

#### Iterating Through Property Key / Value Pairs

To iterate through Entity properties, use the convenience instance property _properties_, which returns a _Dictionary\<String, AnyObject\>_ instance. Below is an example of iterating through a Person Entity's properties.

```swift
for (key, value) in person.properties {
	print("Key: \(key) with Value: \(value)")
}
```

## Groups

Entities are organized in collections when they are of the same type. For example, you may have a collection of Book Entities, Video Entities, Note Entities, and so on. What happens when your model needs to organize Entities that are of different types into a collection? This is where groups come in. Through groups, it is possible to organize Entities of different types, or even the same type, into organized collections.

#### Adding Groups

To add a group to an Entity, use the _addGroup_ instance method. For example, you may have two Entity types, Photo and Video. In your application, you are allowing your user to store a favorites list of different media items. To organize these two types into a single collection, we can add the _Favorites_ group to the Entities we want to include. The code below demonstrates this.

```swift
// Add to the Favorites group.
let video1: Entity = Entity(type: "Video")
video1.addGroup("Favorites")

// Add to the Favorites group.
let video2: Entity = Entity(type: "Video")
video2.addGroup("Favorites")

// Do not add to the Favorites group.
let video3: Entity = Entity(type: "Video")

// Add to the Favorites group.
let photo1: Entity = Entity(type: "Photo")
photo1.addGroup("Favorites")

// Add to the Favorites group.
let photo1: Entity = Entity(type: "Photo")
photo2.addGroup("Favorites")

// Do not add to the Favorites group.
let photo3: Entity = Entity(type: "Photo")
```

Now in the _Favorites_ group, there are Entities -- video1, video2, photo1, photo2, and not video3, and photo3. Although search is not discussed in this section, an example of how search is affected would better articulate this example. Below is how a search query would look when using groups, rather than types.

```swift
let graph: Graph = Graph()

// Search without groups.
let favoritesA: Array<Entity> = graph.searchForEntity(types: ["Photo", "Video"]).filter { (entity: Entity) -> Bool in
	return entity.hasGroup("Favorites")
}

// Search with groups.
let favoritesB: Array<Entity> = graph.searchForEntity(groups: ["Favorites"])
```

Both search results would be equal, though, what if a new type is added to _Favorites_, such as Book?. Maintenance would become an issue. When searching by groups, adding as many types to _Favorites_  would require zero maintenance for the search queries.

#### Removing Groups

To remove a group from an Entity, use the _removeGroup_ instance method. Below is an example of removing the _Favorites_ group from an Entity.

```swift
if video.removeGroup("Favorites") {
	// Do something.
}
```

#### Checking Group Membership

To check if an entity is part of a group, use the _hasGroup_ instance method. Below is an example of checking whether or not an Entity is part of the _Favorites_ group.

```swift
if video.hasGroup("Favorites") {
	// Do something.
}
```

#### Iterating Through Groups

To iterate through the groups that an Entity is a part of, use the _groups_ instance property, which is an _Array\<String\>_ type. Below is an example of iterating through the groups of a given Person Entity.

```swift
for group in person.groups {
	print("Group: \(group)")
}
```

## NodeClass

The Entity Class is part of the _NodeClass_ family, which defines objects used for modeling data. To test the _NodeClass_ of an Entity, the following code may be used.

```swift
if .Entity == person.nodeClass {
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

## Saving An Entity

When an Entity is created, a CoreData record is made, but it is not yet saved. Rather than saving each initialized Entity, or when adding new properties or groups, GraphKit uses a transaction approach. This means that many changes may be made to an Entity or collection of Entity objects, and the save may happen in a single call. If there is a failure for some reason, then none of the inserts, updates, or deletes are persisted. This feature allows complex mappings to be made without the worry of a single data point being lost. Below is an example of saving a couple Entity objects in a single call.

```swift
let graph: Graph = Graph()

let person: Entity = Entity(type: "Person")
person["firstName"] = "Elon"
person["lastName"] = "Musk"
person["age"] = 44
person.addGroup("Male")

let company: Entity = Entity(type: "Company")
company["name"] = "Tesla Motors"
let path: String = NSBundle.mainBundle().pathForResource("TeslaMotors", ofType: "png")!
company["image"] = UIImage(contentsOfFile: path)
company.addGroup("Automotive")

graph.save { (success: Bool, error: NSError?) in
	// Do something.
}
```
## Deleting An Entity

To delete an Entity, use the _delete_ instance method. Below is an example of deleting an Entity and saving that deletion.

```swift
let graph: Graph = Graph()

person.delete()

graph.save()
```
