A Bond is a model object that represents a relationship between two [Entities](https://github.com/CosmicMind/GraphKit/wiki/Entity). To form meaningful relationships, Bonds use a relationship structure, _Subject Bond Object_, which simplifies the modeling effort. For example, "_Person is an Employee of Company_". Person and Company are forming a relationship. The Bond between the two is the Person is an Employee of the Company.  In code, the following is how this would look.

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

Notice that information about the relationship is stored within the Bond leaving both _Mark_ and _Facebook_ to form other relationships freely. This is a key principal when using Bonds.

## Subject

The _subject_ instance property is an _Optional_ Entity type. The subject of a relationship is the person, place, thing, or idea that is doing or being something. You can find the subject of a relationship if you can find the verb. Ask the question, "Who or what 'verbs' or 'verbed'?" and the answer to that question is the subject. For example, "who works for Facebook?" -- _Mark works for Facebook_.

## Object

The _object_ instance property is an _Optional_ Entity type. A complete relationship contains two parts: a _subject_ and an _object_. The subject is what (or whom) the relationship is about, while the object tells something about the subject.

## Properties

A Bond may add property key / value pairs that are accessed through subscripts. Properties allow for Bond objects to act like a _Dictionary_ type that stores any amount of data in an easily accessible format. It is not necessary for all Bond objects of the same type to have the same keys. This is a major advantage, as the Bond becomes schemaless allowing for fast prototyping, and removing the need to migrate models between versions of your application.
