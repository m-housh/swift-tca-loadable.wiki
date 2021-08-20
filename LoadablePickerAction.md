# LoadablePickerAction

Represents the actions take by a loadable picker view.

``` swift
public enum LoadablePickerAction<Element, Id: Hashable, Failure: Error> 
```

## Enumeration Cases

### `binding`

Changes to the picker state.

``` swift
case binding(BindingAction<LoadablePickerState<Element, Id, Failure>>)
```

### `loadable`

Load actions.

``` swift
case loadable(LoadableAction<[Element], Failure>)
```
