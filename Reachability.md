### currentFlags
Holds the current SCNetworkReachabilityFlags value  when the network connectivity changes.  :returns: SCNetworkReachabilityFlags? 
```swift
private var currentFlags: SCNetworkReachabilityFlags
```
### queue
Internal dispatch queue for connectivity watching.  :returns: dispatch_queue_t? 
```swift
private lazy var queue: dispatch_queue_t =
```
### isRunningOnDevice
A boolean flag that indicates the user  is using a mobile device or not.  :returns: Bool 
```swift
public var isRunningOnDevice: Bool =
```
### undefined
A Class level method that returns a Reachability  instance that detects network connectivity changes.  :returns: Reachability 
```swift
public class func reachabilityForInternetConnection() -> Reachability
```
### init
A Constructor that allows for the SCNetworkReachability  reference to be set externally.  :param: reachability SCNetworkReachability An external SCNetworkReachability  reference. 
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
When the status changes, this method calls the  Delegate handles.  :param: flags SCNetworkReachabilityFlags Flags that determine  the changed state. 
```swift
private func statusDidChange(flags: SCNetworkReachabilityFlags)
```
### isRaachable
Determines whether the network is reachable or not.  :returns: Bool 
```swift
private func isReachable(flags: SCNetworkReachabilityFlags) -> Bool
```
### isWWAN
Determines whether the network is WWAN.  :returns: Bool 
```swift
private func isWWAN(flags: SCNetworkReachabilityFlags) -> Bool
```
