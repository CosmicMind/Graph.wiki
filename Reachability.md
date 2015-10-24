### currentFlags

```swift
private var currentFlags: SCNetworkReachabilityFlags
```

### queue

```swift
private lazy var queue: dispatch_queue_t =
```

### isRunningOnDevice

```swift
public var isRunningOnDevice: Bool =
```

### undefined

```swift
public class func reachabilityForInternetConnection() -> Reachability
```

### init

```swift
public convenience init(reachability: SCNetworkReachability)
```

### startWatcher

```swift
public func startWatcher() -> Bool
```

### stopWatcher

```swift
public func stopWatcher()
```

### watcherUpdate

```swift
private func watcherUpdate()
```

### statusDidChange

```swift
private func statusDidChange(flags: SCNetworkReachabilityFlags)
```

### isRaachable

```swift
private func isReachable(flags: SCNetworkReachabilityFlags) -> Bool
```

### isWWAN

```swift
private func isWWAN(flags: SCNetworkReachabilityFlags) -> Bool
```

