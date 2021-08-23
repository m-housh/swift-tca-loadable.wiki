# LoadablePickerEnvironment

Represents the environment for a loadable list.

``` swift
public struct LoadablePickerEnvironment<Element, LoadRequest, Failure: Error> 
```

## Initializers

### `init(load:mainQueue:)`

Create a new environment.

``` swift
public init(
    load: @escaping (LoadRequest) -> Effect<[Element], Failure>,
    mainQueue: AnySchedulerOf<DispatchQueue>
  ) 
```

#### Parameters

  - load: Load the items.
  - mainQueue: The main dispatch queue.

### `init(environment:)`

Wraps a `LoadableEnvironmentRepresentable` in a `LoadablePickerEnvironment`

``` swift
public init<Environment: LoadableEnvironmentRepresentable>(
    environment loadableEnvironment: Environment
  )
  where
    Environment.LoadedValue == [Element],
    Environment.LoadRequest == LoadRequest,
    Environment.Failure == Failure
```

#### Parameters

  - environment: The loadable environment to transform into a list environment.

## Properties

### `load`

Load the items.

``` swift
public var load: (LoadRequest) -> Effect<[Element], Failure>
```

### `mainQueue`

The main dispatch queue.

``` swift
public var mainQueue: AnySchedulerOf<DispatchQueue>
```

### `failing`

<dl>
<dt><code>DEBUG</code></dt>
<dd>

A concrete `LoadablePickerEnvironment` that fails when used.

``` swift
public static var failing: Self 
```

</dd>
</dl>

### `noop`

A concrete `LoadablePickerEnvironment` that does nothing.

``` swift
public static var noop: Self 
```
