### currentFlags

private var currentFlags: SCNetworkReachabilityFlags

### queue

private lazy var queue: dispatch_queue_t =

### isRunningOnDevice

public var isRunningOnDevice: Bool =

### undefined

public class func reachabilityForInternetConnection() -> Reachability

### init

public convenience init(reachability: SCNetworkReachability)

### startWatcher

public func startWatcher() -> Bool

### stopWatcher

public func stopWatcher()

### watcherUpdate

private func watcherUpdate()

### statusDidChange

private func statusDidChange(flags: SCNetworkReachabilityFlags)

### isRaachable

private func isReachable(flags: SCNetworkReachabilityFlags) -> Bool

### isWWAN

private func isWWAN(flags: SCNetworkReachabilityFlags) -> Bool

