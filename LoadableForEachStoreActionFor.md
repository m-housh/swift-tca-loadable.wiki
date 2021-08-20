# LoadableForEachStoreActionFor

Convenience for when the element is `Identifiable`.

``` swift
public typealias LoadableForEachStoreActionFor<
  Element,
  ElementAction,
  Failure: Error
> = LoadableForEachAction<Element, ElementAction, Element.ID, Failure> where Element: Identifiable
```
