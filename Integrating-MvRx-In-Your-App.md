# Steps Required
### Update Your Base Activity
MvRx ships with a [BaseMvRxActivity](https://github.com/airbnb/MvRx/blob/master/mvrx/src/main/kotlin/com/airbnb/mvrx/BaseMvRxActivity.kt) that has the necessary setup code. It is recommended that you make your base activity just extend this. It adds very little overhead when not using MvRx and ensures that things will be set up correctly.

If this is not practical for your app, you can copy implementation details from that class into your own base Activity.

### Update Your Base Fragment
Similar to your Activity, MvRx ships with a [BaseMvRxFragment](https://github.com/airbnb/MvRx/blob/master/mvrx/src/main/kotlin/com/airbnb/mvrx/BaseMvRxFragment.kt) that has the necessary setup code. It is recommended that you make your base fragment just extend this. It adds very little overhead when not using MvRx and ensures that things will be set up correctly.

If this is not practical for your app, you can copy implementation details from that class into your own base Fragment. The reason we don't ship it is because we recommend that apps have their own BaseFragment in which they can put shared code like logging or helper methods. We do, however, recommend that _that_ class extend `BaseMvRxFragment`

### Create Your Own Base ViewModel
MvRx runs a number of [debug checks](https://github.com/airbnb/MvRx/wiki#debug-checks) to ensure that your usage of MvRx is correct. In order for that to run, you must create your own base ViewModel that passes in the correct value for `debugMode`.
An example of this would look like [this](https://github.com/airbnb/MvRx/blob/master/sample/src/main/java/com/airbnb/mvrx/sample/core/MvRxViewModel.kt):
```kotlin
abstract class MvRxViewModel<S : MvRxState>(initialState: S) : BaseMvRxViewModel<S>(initialState, debugMode = BuildConfig.DEBUG)
```

All this does is ensure that the debug checks are run at the right time and exposes a new ViewModel for your features to extend.

We can't ship a `MvRxViewModel` directly because you have to use the BuildConfig class from your own application.