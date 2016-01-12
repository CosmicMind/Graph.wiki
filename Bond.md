A Bond is a model object that represents a relationship between two [Entities](https://github.com/CosmicMind/GraphKit/wiki/Entity). To distinguish between different Bond types, the _type_ instance property is set upon instantiation of a new Bond. To form meaningful relationships, sentence structures are used, with a _subject_ and _object_ that form the relationship. For example, we have two Entity types, a Person and a Company. The relationship between the two is that the Person is an Employee of the Company. So how is this modeled? In a sentence it would be, _Person is Employee of Company_. The Person is the _subject_ in this case, and the _object_ is the Company. In code, the following is how this would be achieved.

```swift
// Create a Person Entity.
let person: Entity = Entity(type: "Person")
person["firstname"] = "Mark"
person["lastname"] = "Zuckerberg"

// Create a Company Entity.
let company: Entity = Entity(type: "Company")
company["name"] = "Facebook"

// Create an Employee Bond.
let employee: Bond = Bond(type: "Employee")
employee["startdate"] = "February 4, 2004"

// Make the relationship.
employee.subject = user
employee.object = company
```

Notice that information about the relationship is stored within the Bond leaving both _Mark_ and _Facebook_ to form other relationships freely without any of the relationship information. This is a key principal when using Bonds.

## Subject

A _subject_ is an optional Entity that forms part of a relationship that a Bond represents. The _subject_ is the focus of the relationship. In the above example, _Mark_ is considered the _subject_.

## Object

An _object_ is an optional Entity that forms part of a relationship that a Bond represents. The _object_ is not the focus, rather what the focus is relating to. In the above example, _Mark_, which is who we are talking about, is being related to _Facebook_. _Facebook_ is considered the _object_.

## Properties

A Bond may add property key / value pairs that are accessed through subscripts. Properties allow for Bond objects to act like a _Dictionary_ type that stores any amount of data in an easily accessible format. It is not necessary for all Bond objects of the same type to have the same keys. This is a major advantage, as the Bond becomes schemaless allowing for fast prototyping, and removing the need to migrate models between versions of your application.

#### Setting Property Key / Value Pairs

Entity objects may store property values, which are key / value pairs. For example, setting the _firstname_ and _age_ of a User.

```swift
user["firstname"] = "Eve"
user["age"] = 27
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
