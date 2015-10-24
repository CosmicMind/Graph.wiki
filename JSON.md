### description

```swift
public var description: String
```

### asArray

```swift
public var asArray: Array<AnyObject>?
```

### asDictionary

```swift
public var asDictionary: Dictionary<String, AnyObject>?
```

### asString

```swift
public var asString: String?
```

### asInt

```swift
public var asInt: Int?
```

### asDouble

```swift
public var asDouble: Double?
```

### asFloat

```swift
public var asFloat: Float?
```

### asBool

```swift
public var asBool: Bool?
```

### asNSData

```swift
public var asNSData: NSData?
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

