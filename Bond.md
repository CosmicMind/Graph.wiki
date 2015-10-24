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

```swiftpublic var properties: Dictionary<String, AnyObject>```

### subject

```swiftpublic var subject: Entity?```

### object

```swiftpublic var object: Entity?```

### init

```swiftinternal init(bond: ManagedBond)```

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

### properties

```swiftpublic subscript(name: String) -> AnyObject?```

### delete

```swiftdelete
    
    public func delete()```

