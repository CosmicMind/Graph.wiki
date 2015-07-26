### init
Constructor. 
```swift
public init()
```
### get
Sends a GET request.  :param: url NSURL URL destination.  :param: completion (json: JSON?, error: NSError?) -> () An Optional callback. 
```swift
public func get(url: NSURL, completion: (json: JSON?, error: NSError?) -> ())
```
### post
Sends a POST request.  :param: url NSURL URL destination.  :param: json JSON? An Optional JSON block to send.  :param: completion (json: JSON?, error: NSError?) -> () An Optional callback. 
```swift
public func post(url: NSURL, json: JSON?, completion: (json: JSON?, error: NSError?) -> ())
```
