# Types

  - [EditModeAction](./EditModeAction):
    Represents the actions for changing the edit mode.
  - [EditMode](./EditMode)
  - [ListAction](./ListAction):
    Represents common actions that can be taken on lists.
  - [LoadableForEachAction](./LoadableForEachAction):
    Represents the actions taken on a loadable for each view.
  - [LoadableListAction](./LoadableListAction):
    Represents the actions that can be taken on a loadable list view.
  - [LoadablePickerAction](./LoadablePickerAction):
    Represents the actions take by a loadable picker view.
  - [Loadable](./Loadable):
    Represents the different states of a loadable item.
  - [LoadableAction](./LoadableAction):
    The actions that a loadable view can use.
  - [LoadError](./LoadError)
  - [UserAction](./UserAction)
  - [EditButton](./EditButton):
    Represents a composable style edit button.
  - [LoadableForEachEnvironment](./LoadableForEachEnvironment):
    Represents the environment for a `LoadableForEach` view.
  - [LoadableForEachState](./LoadableForEachState):
    Represents the state for a loadable for each view.
  - [LoadableForEachStore](./LoadableForEachStore):
    A loadable list view that gives the caller access to a `ForEachStore`, once the elements have loaded.
  - [LoadableListEnvironment](./LoadableListEnvironment):
    Represents the environment for a loadable list.
  - [LoadableListState](./LoadableListState):
    Represents the state of a loadable list view.
  - [LoadableList](./LoadableList):
    A loadable view that shows a list of items once they've been loaded.
  - [LoadablePickerEnvironment](./LoadablePickerEnvironment):
    Represents the environment for a loadable list.
  - [LoadablePickerState](./LoadablePickerState):
    Represents the state of a loadable picker view.
  - [LoadablePicker](./LoadablePicker):
    A picker whose elements can be loaded.
  - [EmptyLoadRequest](./EmptyLoadRequest):
    An empty load request type.
  - [LoadableEnvironment](./LoadableEnvironment):
    A concrete `LoadableEnvironmentRepresentable` type.
  - [LoadableView](./LoadableView):
    A view that can handle loadable items using the `ComposableArchitecture` pattern.  You will most likely want to make a more concrete
    view that fits your needs, using this internally.
  - [User](./User)

# Protocols

  - [LoadableEnvironmentRepresentable](./LoadableEnvironmentRepresentable):
    An environment that can load an item.

# Global Typealiases

  - [LoadableForEachEnvironmentFor](./LoadableForEachEnvironmentFor):
    A convenience for when the element is `Identifiable` and there is an `EmptyLoadRequest`.
  - [LoadableForEachStateFor](./LoadableForEachStateFor):
    Convenience for when the element is `Identifiable`.
  - [LoadableForEachStoreActionFor](./LoadableForEachStoreActionFor):
    Convenience for when the element is `Identifiable`.
  - [LoadableListEnvironmentFor](./LoadableListEnvironmentFor)
  - [LoadableListStateFor](./LoadableListStateFor)
  - [LoadableListActionFor](./LoadableListActionFor)
  - [LoadablePickerEnvironmentFor](./LoadablePickerEnvironmentFor)
  - [LoadablePickerStateFor](./LoadablePickerStateFor)
  - [LoadablePickerActionFor](./LoadablePickerActionFor)
  - [LoadableActionsFor](./LoadableActionsFor)

# Global Variables

  - [userReducer](./userReducer)

# Extensions

  - [Reducer](./Reducer)
  - [View](./View)
