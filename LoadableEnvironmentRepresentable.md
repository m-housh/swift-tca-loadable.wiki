# LoadableEnvironmentRepresentable

An environment that can load an item.

``` swift
public protocol LoadableEnvironmentRepresentable 
```

## Requirements

### LoadedValue

The type that the environment can load.

``` swift
associatedtype LoadedValue
```

### LoadRequest

The request type

``` swift
associatedtype LoadRequest
```

### Failure

The failure type.

``` swift
associatedtype Failure: Error
```

### load

The method that loads the item.

``` swift
var load: (LoadRequest) -> Effect<LoadedValue, Failure> 
```

### mainQueue

The main dispatch queue.

``` swift
var mainQueue: AnySchedulerOf<DispatchQueue> 
```
