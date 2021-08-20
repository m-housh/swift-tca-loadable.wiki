# ListAction

Represents common actions that can be taken on lists.

``` swift
public enum ListAction: Equatable 
```

## Inheritance

`Equatable`

## Enumeration Cases

### `delete`

Delete rows from the list.

``` swift
case delete(IndexSet)
```

### `move`

Move rows in the list.

``` swift
case move(IndexSet, Int)
```
