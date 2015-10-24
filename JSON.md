### array

public var array: Array<AnyObject>?

### dictionary

public var dictionary: Dictionary<String, AnyObject>?

### description

public var description: String

### string

public var string: String?

### int

public var int: Int?

### double

public var double: Double?

### double

public var float: Float?

### bool

public var bool: Bool?

### dataValue

public var data: NSData?

### parse

public class func parse(data: NSData, options: NSJSONReadingOptions = .AllowFragments) -> JSON?

### parse

public class func parse(json: String) -> JSON?

### serialize

public class func serialize(object: AnyObject) -> NSData?

### stringify

public class func stringify(object: AnyObject) -> String?

### init

public required init(_ object: AnyObject)

### operator [0...count - 1]

public subscript(index: Int) -> AnyObject?

### operator [0...count - 1]

public subscript(index: Int) -> JSON?

### operator [key 1...key n]

public subscript(key: String) -> AnyObject?

### operator [key 1...key n]

public subscript(key: String) -> JSON?

