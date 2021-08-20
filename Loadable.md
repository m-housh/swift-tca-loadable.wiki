# Loadable

Represents the different states of a loadable item.

``` swift
@dynamicMemberLookup
public enum Loadable<Value, Failure: Error> 
```

## Inheritance

`Equatable`

## Enumeration Cases

### `notRequested`

Item has not yet been loaded.

``` swift
case notRequested
```

### `isLoading`

Item is in the process of loading and any previously loaded state.

``` swift
case isLoading(previous: Value?)
```

### `loaded`

Item has successfully loaded.

``` swift
case loaded(Value)
```

### `failed`

Item failed to load.

``` swift
case failed(Failure)
```

## Properties

### `rawValue`

The current value of the item, if it has been previously loaded.

``` swift
public var rawValue: Value? 
```
