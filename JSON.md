### array

```swiftpublic var array: Array<AnyObject>?```

### dictionary

```swiftpublic var dictionary: Dictionary<String, AnyObject>?```

### description

```swiftpublic var description: String```

### string

```swiftpublic var string: String?```

### int

```swiftpublic var int: Int?```

### double

```swiftpublic var double: Double?```

### double

```swiftpublic var float: Float?```

### bool

```swiftpublic var bool: Bool?```

### dataValue

```swiftpublic var data: NSData?```

### parse

```swiftpublic class func parse(data: NSData, options: NSJSONReadingOptions = .AllowFragments) -> JSON?```

### parse

```swiftpublic class func parse(json: String) -> JSON?```

### serialize

```swiftpublic class func serialize(object: AnyObject) -> NSData?```

### stringify

```swiftpublic class func stringify(object: AnyObject) -> String?```

### init

```swiftpublic required init(_ object: AnyObject)```

### operator [0...count - 1]

```swiftpublic subscript(index: Int) -> AnyObject?```

### operator [0...count - 1]

```swiftpublic subscript(index: Int) -> JSON?```

### operator [key 1...key n]

```swiftpublic subscript(key: String) -> AnyObject?```

### operator [key 1...key n]

```swiftpublic subscript(key: String) -> JSON?```

