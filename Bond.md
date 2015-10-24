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

### subject

public var subject: Entity?

### object

public var object: Entity?

### init

internal init(bond: ManagedBond)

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

### properties

public subscript(name: String) -> AnyObject?

### delete

delete
    
    public func delete()

