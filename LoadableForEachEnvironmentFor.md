# LoadableForEachEnvironmentFor

A convenience for when the element is `Identifiable` and there is an `EmptyLoadRequest`.

``` swift
public typealias LoadableForEachEnvironmentFor<Element, Failure: Error> =
  LoadableForEachEnvironment<Element, Element.ID, EmptyLoadRequest, Failure>
where Element: Identifiable
```
