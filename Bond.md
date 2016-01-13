A Bond is a model object that represents a relationship between two [Entities](https://github.com/CosmicMind/GraphKit/wiki/Entity). To distinguish between different Bond types, the _type_ instance property is set upon instantiation of a new Bond. To form meaningful relationships, sentence structures are used, with a _subject_ and _object_ that form the relationship. For example, we have two Entity types, a Person and a Company. The relationship between the two is that the Person is an Employee of the Company. So how is this modeled? In a sentence it would be, _Person is an Employee of Company_. The Person is the _subject_, and the _object_ is the Company. In code, the following is how this would look.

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

To form meaningful relationships, Bonds use a sentence structure, _Subject Relationship Object_, which simplifies the modeling effort. For example, _Person is an Employee of Company_, and with real world information, _Mark is an Employee of Facebook_. The _subject_ is Mark, which is the focus of the relationship being made with the _object_ Facebook. When choosing to set the _subject_, it is easiest to think -- who, or what is making the relationship?

The _subject_ instance property is an _Optional_ Entity type. This means that Bonds do not require the _subject_ property to be set in order to persist. A situation where the _subject_ may not be set, is in an asynchronous remote network request that is waiting for a result. For example, the question to the remote service may be, _who joined the Company recently_? Your application may form the relationship prior to the request. Once the result is in, the relationship is completed and persisted.

The _Optional_ type may be used to handle failures as well. For example, during the asynchronous remote call, a network failure may happen. Once the network is established, a search for Employee Bonds without a _subject_ would trigger the request again. This reduces the management of requests and utilizes data as the driving force of the application.

## Object

An _object_ is an optional Entity that forms part of a relationship that a Bond represents. The _object_ is not the focus, rather what the focus is relating to. In the above example, _Mark_, which is who we are talking about, is being related to _Facebook_. _Facebook_ is considered the _object_.

## Properties

A Bond may add property key / value pairs that are accessed through subscripts. Properties allow for Bond objects to act like a _Dictionary_ type that stores any amount of data in an easily accessible format. It is not necessary for all Bond objects of the same type to have the same keys. This is a major advantage, as the Bond becomes schemaless allowing for fast prototyping, and removing the need to migrate models between versions of your application.
