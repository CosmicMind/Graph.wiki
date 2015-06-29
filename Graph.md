### Overview

Welcome to Graph. The power house of GraphKit. To take full advantage of the GraphKit framework, an in-depth understanding would serve anyone well, but it is not necessary. Graph packs such a big punch, that even general knowledge may be enough for your current and future projects. In this section, an overview of Graph will be given and anywhere there is a chance to give a pro-tip, we will. So let's get started. 

### What is Graph?

Graph is an API written on top of Apple's CoreData that allows for flexible data persistence and requires no premeditated planning, schemas, configurations, or anything that is typical when working with information on iOS and OSX. It is **thread-safe** and completely **data-driven**. Some of this may sound cryptic to beginners and to pros very enticing. 

Some of the immediate **benefits to using Graph** are: 

* Time saved from setting up simple and complex CoreData models
* The ability to quickly prototype very complex data relationships
* Graph can store practically anything 

### Creating a Graph

One of the key design requirements to Graph was that an instance may be created in any line of code that lives in any view controller, delegate, class ... anywhere, with the mandate that all information be accessible and connected. Typically frameworks allow this type of structure through Singletons, which require maintenance of a single instance to coordinate such connectivity. Singletons are wonderful, but create many complications that may be avoided.

When creating an instance of Graph, you are guaranteed to have access to any piece of information that any Graph instance created, thus your application may be written compactly in a decoupled form with data driving the entire experience. 

```swift
let graph: Graph = Graph()
```

> Pro Tip
>
```swift
let g1: Graph = Graph()
let g2: Graph = Graph()
let g3: Graph = Graph()
```
> 
> All instances of Graph share the same data even though they are accessed and managed separately.  

### How Graph Expands Functionality

Graph expands its features through the nodes it stores. Rather than bloating a single API, node objects offer different features that may be used alone or together to form rich relationships and robust data sets. There are currently three node classes: 

* [Entity](https://github.com/GraphKit/GraphKit/wiki/Entity)
* [Bond](https://github.com/GraphKit/GraphKit/wiki/Bond)
* [Action](https://github.com/GraphKit/GraphKit/wiki/Action)

### Saving Graph

A save to the graph is in the form of a transaction. Either all data in a single save is stored, or none. This is crucial when working with reliable and sensitive information. The process is very simple -- create, modify, or delete any node and then call the save method that has an optional completion block. If you have not read on the different node classes, it is not necessary to understand what is happening below. 

```swift
let user: Entity = Entity(type: "User")
user["name"] = "Eve"

let book: Entity = Entity(type: "Book")
book["title"] = "The Holographic Universe"
book.addGroup("physics")

let read: Action = Action(type: "Read")
read.addSubject(user)
read.addObject(book)

graph.save { (success: Bool, error: NSError?) in
	// do something
}
```

That's it. The single **graph.save** call saved everything, from the user and book entities to the actionable information that Eve read the book. The transaction says that either everything was saved or nothing, so in this case, your application may reliable search for the above information knowing that all parts are intact. 

### Watching Graph

A save completion block is nice and useful for letting us know that Graph has finished its business and all data is where it should be. As much of a convenience the save completion block provides, it is limiting that all subsequent logic exist in the block, or follows the the line of code where graph calls save. This is normal and usually satisfies most projects. Graph expands on this further by providing a watching facility that allows for changes in the Graph to be observed anywhere within your application. 

By adding the **GraphDelegate** Protocol to a class the **graph.watch** API methods come to life. Below extends on the above example, where we watch for when a user reads a book and then can react with a recommendation of a new book to read, or some other reactive behaviour. 

```swift
class ViewController: GraphDelegate {

...

override func viewDidLoad() {
	super.viewDidLoad()
	graph.watch(Action: "Read")
}

...

let read: Action = Action(type: "Read")

...

graph.save(nil)

...

func graph(graph: Graph, didInsertAction action: Action) {
	// do something
}

```

That's it. Letting graph know that it should watch for "Read" Action types triggers the appropriate delegation method. The incredible part that hopefully one sees is that the delegation method does not need to exist in the same controller that executed the graph.save method, as well, the graph.watch call does not even need to be the same Graph instance. This is the ultimate form of decoupling. For example, a view controller may have two child view controllers that each have their own instance of Graph. Both child view controllers may watch for changes in the Graph. The parent view controller may alter the data that Graph manages and instantly triggers the watcher delegation methods in the child controllers. The beautiful part is that the data that is passed in the delegation method is reliably in the persistence layer, safely stored in CoreData.

The following is a list of the current graph.watch API methods available: 

```swift
func watch(Entity type: String!)
func watch(EntityGroup name: String!)
func watch(EntityProperty name: String!)

func watch(Action type: String!)
func watch(ActionGroup name: String!)
func watch(ActionProperty name: String!)

func watch(Bond type: String!)
func watch(BondGroup name: String!)
func watch(BondProperty name: String!)
```

The following is a list of the current delegation methods that **GraphDelegate** offers when triggered by a graph.watch event: 

```swift
optional func graph(graph: Graph, didInsertEntity entity: Entity)
optional func graph(graph: Graph, didDeleteEntity entity: Entity)
optional func graph(graph: Graph, didInsertEntity entity: Entity, group: String!)
optional func graph(graph: Graph, didInsertEntity entity: Entity, property: String, value: AnyObject)
optional func graph(graph: Graph, didUpdateEntity entity: Entity, property: String, value: AnyObject)
	
optional func graph(graph: Graph, didInsertAction action: Action)
optional func graph(graph: Graph, didUpdateAction action: Action)
optional func graph(graph: Graph, didDeleteAction action: Action)
optional func graph(graph: Graph, didInsertAction action: Action, group: String)
optional func graph(graph: Graph, didInsertAction entity: Action, property: String, value: AnyObject)
optional func graph(graph: Graph, didUpdateAction entity: Action, property: String, value: AnyObject)
	
optional func graph(graph: Graph, didInsertBond bond: Bond)
optional func graph(graph: Graph, didDeleteBond bond: Bond)
optional func graph(graph: Graph, didInsertBond bond: Bond, group: String)
optional func graph(graph: Graph, didInsertBond entity: Bond, property: String, value: AnyObject)
optional func graph(graph: Graph, didUpdateBond entity: Bond, property: String, value: AnyObject)
```

### Searching Graph

Graph offers an extensive search API that is extended by the data structures it returns. Further more, it offers search through the relationships of the nodes it stores. A few examples should help to shed light on how search works. Reading on the different node classes would help in understanding how to fully leverage search, but is not necessary to get the examples below: 

Example # 1 

Searching for a type of Entity, Action, or Bond. 

```swift
let users = graph.search(Entity: "User")

let friends = graph.search(Bond: "Friend")

let reads = graph.search(Action: "Read")
```

The above code demonstrates how to search for different node classes based on their type. This is pretty strait forward, and before I expand on this example it is important to note that the key to search is from the perspective of the search. The above code searches from a global view point, which is how most data stores work. A collection is requested and a result is returned. Finding a user's friends would require some iterative relationship mapping that would be a bit tricky and may even be inaccurate if not written correctly.

By perspective, it is possible to search where a principal node becomes the perspective. For example: You have an active user signed into your application, and that user is globally known as the active user. One method of marking a user active is to add them to the "active" group of nodes. Graph may then search the active group for a "User" type. The following code demonstrates this.

```swift
let user: Entity = graph.search(EntityGroup: "active").search("User").last!
```

Now that we have a user object, all searches may happen at the user's perspective. For example, let's search for all the user's friends. 

```swift
let friends: MultiTree<String, Bond> = user.bonds.search("Friend")
```

The **user.bonds** result is a MultiTree, which has an internal search method that returns a subtree based on the search parameters. We may extend the search to return not only the user's friends, but also their family members. For example: 

```swift
let bonds: MultiTree<String, Bond> = user.bonds;
let friends: MultiTree<String, Bond> = bonds.search("Friend")
let family: MultiTree<String, Bond> = bonds.search("Family")
```

or, to combine the search in a single call, it is possible to do the following:

```swift
let relationships: MultiTree<String, Bond> = user.bonds.search("Friend", "Family")
```

Now the relationships variable holds both friends and family. When searching from the user's perspective, queries are simplified and optimal.  