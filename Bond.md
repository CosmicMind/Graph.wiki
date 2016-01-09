A Bond is a model object that represents a relationship between two [Entity](https://github.com/CosmicMind/GraphKit/wiki/Entity) objects. To distinguish between different Bond types, the _type_ instance property is set upon instantiation of a new Bond object. To form meaningful relationships, sentence structures are used, with a _subject_ and _object_ that form the relationship. For example, we have two Entity types, a User and a Book. The User is the Author of the Book, so how is this modeled? In a sentence it would be, _User is Author of Book_. The User is the _subject_ in this case, and the _object_ is the Book. In code, the following is how this would be modeled. 

```swift
// Create a User Entity type.
let user: Entity = Entity(type: "User")

// Create a Book Entity type.
let book: Entity = Entity(type: "Book")

// Create an Author Bond type.
let author: Bond = Bond(type: "Author")

// Make the relationship.
author.subject = user
author.object = book
```
Another way to think of this relationship through a sentence structure is, _the Book was Written by the User_. So now the Book is the _subject_, the User is the _object_, and Written is the relationship. In code, our example now looks like the following. 

```swift
// Create a Written Bond type.
let written: Bond = Bond(type: "Written")

// Make the relationship.
written.subject = book
written.object = user
```
Both approaches are acceptable, it really depends on how you would like to think of it. 

## Properties

A Bond may add property key / value pairs that are accessed through subscripts. Properties allow for Bond objects to act like a _Dictionary_ type that stores any amount of data in an easily accessible format. It is not necessary for all Bond objects of the same type to have the same keys. This is a major advantage, as the Bond becomes schemaless allowing for fast prototyping, and removing the need to migrate models between versions of your application. 

#### Setting Property Key / Value Pairs

Bond objects may store property values, which are key / value pairs. For example, setting the _published_ date of an Author relationship. 

```swift
author["published"] = "May 26th 2015"

// or

author["published"] = 27
```

When working with properties, all keys are of type _String_ and values are of type _AnyObject_. This allows any data type to be saved as a property value. In the above example, the _firstname_ value is of type _String_, and the _age_ value is of type _Int_.
Since the value is of type _AnyObject_, it is easy to store binary data, such as _UIImage_, or _NSData_ types. The following snippet demonstrates this. 

```swift
let path: String = NSBundle.mainBundle().pathForResource("Image", ofType: "png")!
book["coverImage"] = UIImage(contentsOfFile: path)
```

#### Accessing Property Key / Value Pairs

Entity objects utilize optionals when working with properties. It is not necessary that all Entity objects of a given type have the same property keys. This reduces unnecessary overhead and works as a benefit when coding. For example, let’s access the _age_ of a User Entity type. 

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

#### Iterating Through Property Key / Value Pairs

To iterate through Entity properties, use the convenience instance property _properties_, which returns a _Dictionary<String, AnyObject>_ instance. Below is an example of iterating through the User Entity type properties.

```swift
for (key, value) in user.properties {
	print("Key: \(key) with Value: \(value)")
}
```