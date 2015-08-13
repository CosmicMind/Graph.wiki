### init
Constructor. 
```swift
public init()
```
### get
Sends a GET request. 
```swift
public func get(url: NSURL, completion: (json: JSON?, error: NSError?) -> ())
```
### post
Sends a POST request. 
```swift
public func post(url: NSURL, json: JSON?, completion: (json: JSON?, error: NSError?) -> ())
```
