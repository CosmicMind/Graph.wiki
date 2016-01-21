A **Relationship** is a model object that **forms a relationship between two Entities**. For example, "Person is an Employee of Company". _Person_ and _Company_ are two Entities that form a Relationship -- of type _Employee_. In code, the following is how this would look.

![GraphKitEntity](http://graphkit.io/GK/GraphKitRelationship.png)

```swift
let graph: Graph = Graph()

// Create a Person Entity.
let person: Entity = Entity(type: "Person")
person["firstName"] = "Mark"
person["lastName"] = "Zuckerberg"

let path: String = NSBundle.mainBundle().pathForResource("MarkZuckerberg", ofType: "png")!
person["photo"] = UIImage(contentsOfFile: path)

// Create a Company Entity.
let company: Entity = Entity(type: "Company")
company["name"] = "Facebook"

// Create an Employee Relationship.
let employee: Relationship = Relationship(type: "Employee")
employee["startDate"] = "February 4, 2004"

// Form the relationship.
employee.subject = person
employee.object = company

graph.save()
```

Notice that information about the relationship is stored within the _Employee_ Relationship leaving both _Mark_ and _Facebook_ to form other relationships freely. This is a key principal when using Relationships.

## Subject

The _subject_ instance property is an _Optional_ Entity type. The subject of a Relationship is the person, place, thing, or idea that is doing or being something. You can find the subject of a Relationship if you can find the verb. Ask the question, "Who or what 'verbs' or 'verbed'?" and the answer to that question is the subject. For example, "who works for Facebook?" -- _Mark works for Facebook_.

## Object

The _object_ instance property is an _Optional_ Entity type. A complete Relationship contains two parts: a _subject_ and _object_. The subject is what (or whom) the Relationship is about, while the object tells something about the subject.
