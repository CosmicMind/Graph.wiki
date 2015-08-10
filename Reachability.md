### isRunningOnDevice
A boolean flag that indicates the user  is using a mobile device or not. 
```swift
public var isRunningOnDevice: Bool =
```
### undefined
A Class level method that returns a Reachability  instance that detects network connectivity changes. 
```swift
public class func reachabilityForInternetConnection() -> Reachability
```
### init
A Constructor that allows for the SCNetworkReachability  reference to be set externally. 
```swift
public convenience init(reachability: SCNetworkReachability)
```
### startWatcher
Start watching for network changes. 
```swift
public func startWatcher() -> Bool
```
### stopWatcher
Stop watching for network changes. 
```swift
public func stopWatcher()
```
