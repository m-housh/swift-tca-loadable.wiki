# LoadableListViewState

Represents the state of a loadable list view.

``` swift
public struct LoadableListViewState<Element, Failure: Error> 
```

## Initializers

### `init(editMode:loadable:)`

Create a new loadable list view state.

``` swift
public init(
    editMode: EditMode = .inactive,
    loadable: Loadable<[Element], Failure> = .notRequested
  ) 
```

#### Parameters

  - editMode: The current edit mode.
  - loadable: The loadable items.

## Properties

### `editMode`

The current edit mode of the view.

``` swift
public var editMode: EditMode
```

### `loadable`

The loadable items.

``` swift
public var loadable: Loadable<[Element], Failure>
```
