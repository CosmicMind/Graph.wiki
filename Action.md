### description

```swift
public override var description: String
```

### asJSON

```swift
public var asJSON: JSON
```

### nodeClass

```swift
public var nodeClass: NSNumber
```

### type

```swift
public var type: String
```

### id

```swift
public var id: String
```

### createdDate

```swift
public var createdDate: NSDate
```

### groups

```swift
public var groups: SortedSet<String>
```

### properties

```swift
public var properties: Dictionary<String, AnyObject>
```

### properties

```swift
public subscript(name: String) -> AnyObject?
```

### subjects

```swift
subjects
    
    public var subjects: SortedSet<Entity>
```

### objects

```swift
public var objects: SortedSet<Entity>
```

### init

```swift
internal init(action: ManagedAction)
```

### init

```swift
public convenience init(type: String)
```

### isEqual

```swift
public override func isEqual(object: AnyObject?) -> Bool
```

### addGroup

```swift
public func addGroup(name: String) -> Bool
```

### hasGroup

```swift
public func hasGroup(name: String) -> Bool
```

### removeGroup

```swift
public func removeGroup(name: String) -> Bool
```

### toggleGroup

```swift
public func toggleGroup(name: String) -> Bool
```

### addSubject

```swift
addSubject
    
    public func addSubject(entity: Entity) -> Bool
```

### removeSubject

```swift
removeSubject
    
    public func removeSubject(entity: Entity) -> Bool
```

### hasSubject

```swift
public func hasSubject(entity: Entity) -> Bool
```

### addObject

```swift
addObject
    
    public func addObject(entity: Entity) -> Bool
```

### removeObject

```swift
removeObject
    
    public func removeObject(entity: Entity) -> Bool
```

### hasObject

```swift
public func hasObject(entity: Entity) -> Bool
```

### delete

```swift
delete
    
    public func delete()
```

