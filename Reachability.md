### currentFlags

```swiftprivate var currentFlags: SCNetworkReachabilityFlags```

### queue

```swiftprivate lazy var queue: dispatch_queue_t =```

### isRunningOnDevice

```swiftpublic var isRunningOnDevice: Bool =```

### undefined

```swiftpublic class func reachabilityForInternetConnection() -> Reachability```

### init

```swiftpublic convenience init(reachability: SCNetworkReachability)```

### startWatcher

```swiftpublic func startWatcher() -> Bool```

### stopWatcher

```swiftpublic func stopWatcher()```

### watcherUpdate

```swiftprivate func watcherUpdate()```

### statusDidChange

```swiftprivate func statusDidChange(flags: SCNetworkReachabilityFlags)```

### isRaachable

```swiftprivate func isReachable(flags: SCNetworkReachabilityFlags) -> Bool```

### isWWAN

```swiftprivate func isWWAN(flags: SCNetworkReachabilityFlags) -> Bool```

