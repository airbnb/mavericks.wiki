**Non-Airbnb engineers**: this page serves as a reference for what MvRx looks like us. Feel free to pick and choose parts that are applicable for you.
**Airbnb employees**: this page contains documentation for the Airbnb-specific APIs added on top of MvRx.

### MvRxFragment
MvRxFragment includes a default layout with:
* An `AirRecyclerView` hooked up to a default `EpoxyController`.
* An `AirToolbar`.
* A footer
* A CoordinatorLayout configured for PopTarts/Snackbars.

#### Setting your EpoxyModels.
Override `buildModels()` in your Fragment. It will get called every time the state for any of your ViewModels changes.

#### Setting a footer
override `buildFooter()` and return a single epoxy model like this:
```kotlin
override fun EpoxyController.buildFooter() = fixedActionFooter {
    val (state) = withState(viewModel1)
    buttonText(state.title)
}
```

#### Initialization
You shouldn't need to use any actual Fragment lifecycles. However, if you need to do any initialization, override `initView`. At that point, the view will have been created and the `Fragment` will be attached to an `Activity`.

#### Wiring up a failure PopTart
To have a retry-able and swipe-able `PopTart` appear for the failure of a network request do:
```kotlin
registerFailurePoptart(viewModel1, AnnotatedDemoState::listing, viewModel1::fetchListing())
```

## TTI

### MvRxViewModel
The Airbnb specific `BaseMvRxViewModel`:
* Adds `execute` extension functions for `AirRequest`.
* Uses a default `SingleFireRequestExecutor` from the `BaseGraph` with which all requests can be executed.