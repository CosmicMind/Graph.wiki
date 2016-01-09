A Bond is a model object that represents a relationship between two [Entity](https://github.com/CosmicMind/GraphKit/wiki/Entity) objects. To distinguish between different Bond types, the _type_ instance property is set upon instantiation of a new Bond object. To form meaningful relationships, sentence structures are used, with a _subject_ and _object_ that form the relationship. For example, we have two Entity types, a User and a Book. The relationship between the two is that the User is the Author of the Book. So how is this modeled? In a sentence it would be, _User is Author of Book_. The User is the _subject_ in this case, and the _object_ is the Book. In code, the following is how this would be achieved.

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