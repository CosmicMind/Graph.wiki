### description

public override var description: String

### asJSON

public var asJSON: JSON

### nodeClass

public var nodeClass: NSNumber

### type

public var type: String

### id

public var id: String

### createdDate

public var createdDate: NSDate

### groups

public var groups: SortedSet<String>

### properties

public var properties: Dictionary<String, AnyObject>

### properties

public subscript(name: String) -> AnyObject?

### subjects

subjects
    
    public var subjects: SortedSet<Entity>

### objects

public var objects: SortedSet<Entity>

### init

internal init(action: ManagedAction)

### init

public convenience init(type: String)

### isEqual

public override func isEqual(object: AnyObject?) -> Bool

### addGroup

public func addGroup(name: String) -> Bool

### hasGroup

public func hasGroup(name: String) -> Bool

### removeGroup

public func removeGroup(name: String) -> Bool

### toggleGroup

public func toggleGroup(name: String) -> Bool

### addSubject

addSubject
    
    public func addSubject(entity: Entity) -> Bool

### removeSubject

removeSubject
    
    public func removeSubject(entity: Entity) -> Bool

### hasSubject

public func hasSubject(entity: Entity) -> Bool

### addObject

addObject
    
    public func addObject(entity: Entity) -> Bool

### removeObject

removeObject
    
    public func removeObject(entity: Entity) -> Bool

### hasObject

public func hasObject(entity: Entity) -> Bool

### delete

delete
    
    public func delete()

