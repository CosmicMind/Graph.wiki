### stringValue
A string representation of  the JSON value.  :returns: String? 
```swift
public var stringValue: String?
```
### integerValue
An integer prepresentation  of the JSON value.  :returns: Int? 
```swift
public var integerValue: Int?
```
### dataValue
A serialized version of the  JSON value.  :returns: NSData? 
```swift
public var dataValue: NSData?
```
### parse
Parse a JSON block. 
```swift
public class func parse(data: NSData!, inout error: NSError?) -> JSON?
```
### parse
Parse a JSON block. 
```swift
public class func parse(json: String!, inout error: NSError?) -> JSON?
```
### serialize
Serialize an object. 
```swift
public class func serialize(object: AnyObject!, inout error: NSError?) -> NSData?
```
### stringify
Stringify an object. 
```swift
public class func stringify(object: AnyObject!, inout error: NSError?) -> String?
```
### init
Constructor. 
```swift
public init(value: AnyObject!)
```
### description
Conforms to the Printable Protocol. Outputs the  data in the OrderedSet in a readable format. 
```swift
public var description: String
```
### operator [0...count - 1]
Allows array like access of the index.  :returns: JSON? 
```swift
public subscript(index: Int) -> JSON?
```
### operator [key 1...key n]
Property key mapping. If the key type is a  String, this feature allows access like a  Dictionary.  :returns: JSON? 
```swift
public subscript(key: String) -> JSON?
```
