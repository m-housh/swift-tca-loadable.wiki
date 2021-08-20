# LoadableForEachAction

Represents the actions taken on a loadable for each view.

``` swift
public enum LoadableForEachAction<
  Element,
  ElementAction,
  Id: Hashable,
  Failure: Error
> 
```

## Enumeration Cases

### `editMode`

The edit mode actions.

``` swift
case editMode(EditModeAction)
```

### `list`

The list actions.

``` swift
case list(ListAction)
```

### `loadable`

The loadable element actions.

``` swift
case loadable(LoadableAction<IdentifiedArray<Id, Element>, Failure>)
```

### `element`

The for each actions for an individual element.

``` swift
case element(id: Id, action: ElementAction)
```
