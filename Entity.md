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
public subscript(name: String) -> AnyObject?
```

### properties

```swift
public var properties: Dictionary<String, AnyObject>
```

### actions

```swift
actions
    
    public var actions: SortedSet<Action>
```

### actionsWhenSubject

```swift
public var actionsWhenSubject: SortedSet<Action>
```

### actionsWhenObject

```swift
public var actionsWhenObject: SortedSet<Action>
```

### bonds

```swift
public var bonds: SortedSet<Bond>
```

### bondsWhenSubject

```swift
public var bondsWhenSubject: SortedSet<Bond>
```

### bondsWhenObject

```swift
public var bondsWhenObject: SortedSet<Bond>
```

### init

```swift
internal init(entity: ManagedEntity)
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

### delete

```swift
public func delete()
```

