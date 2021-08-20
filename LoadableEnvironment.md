# LoadableEnvironment

A concrete `LoadableEnvironmentRepresentable` type.

``` swift
public struct LoadableEnvironment<LoadedValue, LoadRequest, Failure: Error>:
  LoadableEnvironmentRepresentable
```

## Inheritance

[`LoadableEnvironmentRepresentable`](./LoadableEnvironmentRepresentable)

## Initializers

### `init(load:mainQueue:)`

``` swift
public init(
    load: @escaping (LoadRequest) -> Effect<LoadedValue, Failure>,
    mainQueue: AnySchedulerOf<DispatchQueue>
  ) 
```

## Properties

### `load`

``` swift
public var load: (LoadRequest) -> Effect<LoadedValue, Failure>
```

### `mainQueue`

``` swift
public var mainQueue: AnySchedulerOf<DispatchQueue>
```

### `failing`

<dl>
<dt><code>DEBUG</code></dt>
<dd>

``` swift
public static var failing: LoadableEnvironment 
```

</dd>
</dl>

### `noop`

``` swift
public static var noop: LoadableEnvironment 
```
