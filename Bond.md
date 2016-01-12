A Bond is a model object that represents a relationship between two [Entities](https://github.com/CosmicMind/GraphKit/wiki/Entity). To distinguish between different Bond types, the _type_ instance property is set upon instantiation of a new Bond. To form meaningful relationships, sentence structures are used, with a _subject_ and _object_ that form the relationship. For example, we have two Entity types, a Person and a Company. The relationship between the two is that the Person is an Employee of the Company. So how is this modeled? In a sentence it would be, _Person is Employee of Company_. The Person is the _subject_ in this case, and the _object_ is the Company. In code, the following is how this would be achieved.

```swift
// Create a Person Entity.
let person: Entity = Entity(type: "Person")
person["firstName"] = "Mark"
person["lastName"] = "Zuckerberg"

// Create a Company Entity.
let company: Entity = Entity(type: "Company")
company["name"] = "Facebook"

// Create an Employee Bond.
let employee: Bond = Bond(type: "Employee")
employee["startDate"] = "February 4, 2004"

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
