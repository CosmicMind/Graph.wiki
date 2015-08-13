### stopWatcher
Stop watching for network changes. 
```swift
public func stopWatcher()
```
### startWatcher
Start watching for network changes. 
```swift
public func startWatcher() -> Bool
```
### init
A Constructor that allows for the SCNetworkReachability  reference to be set externally. 
```swift
public convenience init(reachability: SCNetworkReachability)
```
### undefined
A Class level method that returns a Reachability  instance that detects network connectivity changes. 
```swift
public class func reachabilityForInternetConnection() -> Reachability
```
### isRunningOnDevice
A boolean flag that indicates the user  is using a mobile device or not. 
```swift
public var isRunningOnDevice: Bool =
```
