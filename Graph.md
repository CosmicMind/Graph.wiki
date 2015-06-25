### Overview

Welcome to Graph. The power house of GraphKit. To take full advantage of the GraphKit framework, an in-depth understanding would serve anyone well, but it is not necessary. Graph packs such a big punch, that even general knowledge may be enough for your current and future projects. In this section, an overview of Graph will be given and anywhere there is a chance to give a pro-tip, we will. So let's get started. 

### What is Graph?

Graph is an API written on top of Apple's CoreData that allows for flexible data persistence and requires no premeditated planning, schemas, configurations, or anything that is typical when working with information on iOS and OS X. It is **thread-safe** and completely **data-driven**. Some of this may sound cryptic to beginners and to pros very enticing. 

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
> All share the same data even though they are accessed and managed individually.  

### How Graph Expands Functionality

Graph expands its features through the nodes it stores. Rather than bloating a single API, node objects offer different features that may be used alone or together to form rich relationships and robust data sets. There are currently three node classes: 

* [Entity](https://github.com/GraphKit/GraphKit/wiki/Entity)
* [Bond](https://github.com/GraphKit/GraphKit/wiki/Bond)
* [Action](https://github.com/GraphKit/GraphKit/wiki/Action)