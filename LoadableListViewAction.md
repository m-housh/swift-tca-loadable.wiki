# LoadableListViewAction

Represents the actions that can be taken on a loadable list view.

``` swift
public enum LoadableListViewAction<Element, Failure: Error> 
```

## Enumeration Cases

### `editMode`

``` swift
case editMode(EditModeAction)
```

### `list`

``` swift
case list(ListAction)
```

### `loadable`

``` swift
case loadable(LoadableAction<[Element], Failure>)
```
