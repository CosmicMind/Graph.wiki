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

public subscript(name: String) -> AnyObject?

### properties

public var properties: Dictionary<String, AnyObject>

### actions

actions
    
    public var actions: SortedSet<Action>

### actionsWhenSubject

public var actionsWhenSubject: SortedSet<Action>

### actionsWhenObject

public var actionsWhenObject: SortedSet<Action>

### bonds

public var bonds: SortedSet<Bond>

### bondsWhenSubject

public var bondsWhenSubject: SortedSet<Bond>

### bondsWhenObject

public var bondsWhenObject: SortedSet<Bond>

### init

internal init(entity: ManagedEntity)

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

### delete

public func delete()

