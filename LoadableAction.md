# LoadableAction

The actions that a loadable view can use.

``` swift
public enum LoadableAction<LoadedValue, Failure: Error> 
```

## Enumeration Cases

### `load`

Load or refresh the item.

``` swift
case load
```

### `loadingCompleted`

The load has completed.

``` swift
case loadingCompleted(Result<LoadedValue, Failure>)
```
