### description

```swiftpublic override var description: String```

### asJSON

```swiftpublic var asJSON: JSON```

### nodeClass

```swiftpublic var nodeClass: NSNumber```

### type

```swiftpublic var type: String```

### id

```swiftpublic var id: String```

### createdDate

```swiftpublic var createdDate: NSDate```

### groups

```swiftpublic var groups: SortedSet<String>```

### properties

```swiftpublic subscript(name: String) -> AnyObject?```

### properties

```swiftpublic var properties: Dictionary<String, AnyObject>```

### actions

```swiftactions
    
    public var actions: SortedSet<Action>```

### actionsWhenSubject

```swiftpublic var actionsWhenSubject: SortedSet<Action>```

### actionsWhenObject

```swiftpublic var actionsWhenObject: SortedSet<Action>```

### bonds

```swiftpublic var bonds: SortedSet<Bond>```

### bondsWhenSubject

```swiftpublic var bondsWhenSubject: SortedSet<Bond>```

### bondsWhenObject

```swiftpublic var bondsWhenObject: SortedSet<Bond>```

### init

```swiftinternal init(entity: ManagedEntity)```

### init

```swiftpublic convenience init(type: String)```

### isEqual

```swiftpublic override func isEqual(object: AnyObject?) -> Bool```

### addGroup

```swiftpublic func addGroup(name: String) -> Bool```

### hasGroup

```swiftpublic func hasGroup(name: String) -> Bool```

### removeGroup

```swiftpublic func removeGroup(name: String) -> Bool```

### toggleGroup

```swiftpublic func toggleGroup(name: String) -> Bool```

### delete

```swiftpublic func delete()```

