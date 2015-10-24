### array

```swift
public var array: Array<AnyObject>?
```

### dictionary

```swift
public var dictionary: Dictionary<String, AnyObject>?
```

### description

```swift
public var description: String
```

### string

```swift
public var string: String?
```

### int

```swift
public var int: Int?
```

### double

```swift
public var double: Double?
```

### double

```swift
public var float: Float?
```

### bool

```swift
public var bool: Bool?
```

### dataValue

```swift
public var data: NSData?
```

### parse

```swift
public class func parse(data: NSData, options: NSJSONReadingOptions = .AllowFragments) -> JSON?
```

### parse

```swift
public class func parse(json: String) -> JSON?
```

### serialize

```swift
public class func serialize(object: AnyObject) -> NSData?
```

### stringify

```swift
public class func stringify(object: AnyObject) -> String?
```

### init

```swift
public required init(_ object: AnyObject)
```

### operator [0...count - 1]

```swift
public subscript(index: Int) -> AnyObject?
```

### operator [0...count - 1]

```swift
public subscript(index: Int) -> JSON?
```

### operator [key 1...key n]

```swift
public subscript(key: String) -> AnyObject?
```

### operator [key 1...key n]

```swift
public subscript(key: String) -> JSON?
```

