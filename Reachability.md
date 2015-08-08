### currentFlags
Holds the current SCNetworkReachabilityFlags value  when the network connectivity changes. 
```swift
private var currentFlags: SCNetworkReachabilityFlags
```
### queue
Internal dispatch queue for connectivity watching. 
```swift
private lazy var queue: dispatch_queue_t =
```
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
### watcherUpdate
Called when the Reachability changes. 
```swift
private func watcherUpdate()
```
### statusDidChange
When the status changes, this method calls the  Delegate handles. 
```swift
private func statusDidChange(flags: SCNetworkReachabilityFlags)
```
### isRaachable
Determines whether the network is reachable or not. 
```swift
private func isReachable(flags: SCNetworkReachabilityFlags) -> Bool
```
### isWWAN
Determines whether the network is WWAN. 
```swift
private func isWWAN(flags: SCNetworkReachabilityFlags) -> Bool
```
