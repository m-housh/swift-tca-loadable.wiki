# LoadableForEachStateFor

Convenience for when the element is `Identifiable`.

``` swift
public typealias LoadableForEachStateFor<Element, Failure: Error> = LoadableForEachState<
  Element, Element.ID, Failure
>
where Element: Identifiable
```
