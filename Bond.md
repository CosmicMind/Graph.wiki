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

### subject

```swift
public var subject: Entity?
```

### object

```swift
public var object: Entity?
```

### init

```swift
internal init(bond: ManagedBond)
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

### properties

```swift
public subscript(name: String) -> AnyObject?
```

### delete

```swift
delete
    
    public func delete()
```

