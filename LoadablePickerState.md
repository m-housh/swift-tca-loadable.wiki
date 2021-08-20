# LoadablePickerState

Represents the state of a loadable picker view.

``` swift
public struct LoadablePickerState<Element, Id: Hashable, Failure: Error> 
```

## Initializers

### `init(loadable:selection:)`

Create a new loadable picker state

``` swift
public init(
    loadable: Loadable<[Element], Failure> = .notRequested,
    selection: Id? = nil
  ) 
```

#### Parameters

  - loadable: The loadable items.
  - selection: The picker selection.

## Properties

### `loadable`

The loadable items.

``` swift
public var loadable: Loadable<[Element], Failure>
```

### `selection`

The picker selection.

``` swift
public var selection: Id?
```
