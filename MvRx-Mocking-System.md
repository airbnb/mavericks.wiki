_Available from 2.0.0-alpha1 release_

MvRx has an integrated mocking system to declare test data for screens and leverage that data with various testing tools. For a high level overview of this system, see [this article series](https://medium.com/airbnb-engineering/better-android-testing-at-airbnb-3f5b90b9c40a).

## Defining Mocks
Mocks are a set of predefined values for your ViewModel states, and are defined on a per view basis, inside each `MvRxView`. To define mocks, have your Fragment (or equivalent) extend `MockableMvRxView` instead of `MvRxView`. Then override the `provideMocks` function.

```kotlin
class MyFragment : Fragment(), MockableMvRxView {

   override fun provideMocks() = ...
}
```

Then use one of the functions `mockSingleViewModel`, `mockTwoViewModels`, or  `mockThreeViewModels`, depending on how many view models your fragment has. All view models must be mocked. If your Fragment has no view models you can use `mockNoViewModels`.

```kotlin
override fun provideMocks() = mockSingleViewModel
(
  viewModelReference = MyFragment::viewModel, 
  defaultState = myDefaultState, 
  defaultArgs = myDefaultArgs 
) {
   // Other mocks are defined here
}
```

Each of these mock methods have a similar structure - you must pass references to the view models you are mocking, as well as a default canonical state for each view model. There is [a utility to help you generate this default state](https://github.com/airbnb/MvRx/wiki/Mock-Printer). 

Lastly, if your Fragment accepts arguments you must pass a mocked instance of those arguments. Similar to the default state, these default arguments should represent the canonical version of your fragment and other mocks will be based off of them. If your fragment does not have arguments you should pass null. 

When a mocked fragment is created it is initialized with the mock arguments (if any) and then its view models are forced to contain only the mocked state.

## Mock Printer for Generating Mocks

## Using Mocks

### Mock Launcher

