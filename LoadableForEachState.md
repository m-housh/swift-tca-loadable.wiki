# LoadableForEachState

Represents the state for a loadable for each view.

``` swift
public struct LoadableForEachState<Element, Id: Hashable, Failure: Error> 
```

## Initializers

### `init(editMode:id:loadable:)`

Create a new state.

``` swift
public init(
    editMode: EditMode = .inactive,
    id: KeyPath<Element, Id>,
    loadable: Loadable<IdentifiedArray<Id, Element>, Failure> = .notRequested
  ) 
```

#### Parameters

  - editMode: The edit mode of the view.
  - id: The key path for an element's id.
  - loadable: The loadable elements..

## Properties

### `editMode`

The edit mode of the view.

``` swift
public var editMode: EditMode
```

### `id`

The key path for an element's id.

``` swift
public var id: KeyPath<Element, Id>
```

### `loadable`

The loadable elements.

``` swift
public var loadable: Loadable<IdentifiedArray<Id, Element>, Failure>
```
