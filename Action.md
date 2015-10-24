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

### properties

```swiftpublic subscript(name: String) -> AnyObject?```

### subjects

```swiftsubjects
    
    public var subjects: SortedSet<Entity>```

### objects

```swiftpublic var objects: SortedSet<Entity>```

### init

```swiftinternal init(action: ManagedAction)```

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

### addSubject

```swiftaddSubject
    
    public func addSubject(entity: Entity) -> Bool```

### removeSubject

```swiftremoveSubject
    
    public func removeSubject(entity: Entity) -> Bool```

### hasSubject

```swiftpublic func hasSubject(entity: Entity) -> Bool```

### addObject

```swiftaddObject
    
    public func addObject(entity: Entity) -> Bool```

### removeObject

```swiftremoveObject
    
    public func removeObject(entity: Entity) -> Bool```

### hasObject

```swiftpublic func hasObject(entity: Entity) -> Bool```

### delete

```swiftdelete
    
    public func delete()```

