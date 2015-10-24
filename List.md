### internalDescription

internal var internalDescription: String

### description

public var description: String

### front

public var front: Element?

### back

public var back: Element?

### cursor

public var cursor: Element?

### next

public var next: Element?

### previous

public var previous: Element?

### isEmpty

public var isEmpty: Bool

### isCursorAtBack

public var isCursorAtBack: Bool

### isCursorAtFront

public var isCursorAtFront: Bool

### init

public init()

### removeAll

public func removeAll()

### insertAtFront

public func insertAtFront(element: Element)

### removeAtFront

public func removeAtFront() -> Element?

### insertAtBack

public func insertAtBack(element: Element)

### removeAtBack

public func removeAtBack() -> Element?

### cursorToFront

public func cursorToFront()

### cursorToBack

public func cursorToBack()

### insertBeforeCursor

public func insertBeforeCursor(element: Element)

### insertAfterCursor

public func insertAfterCursor(element: Element)

### removeAtCursor

public func removeAtCursor() -> Element?

### reset

private func reset()

