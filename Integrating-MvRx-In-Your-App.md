## Steps Required
1. Either extend [BaseMvRxActivity](https://github.com/airbnb/MvRx/blob/master/mvrx/src/main/kotlin/com/airbnb/mvrx/BaseMvRxActivity.kt) or copy its setup code into your base Activity.
2. Either extend [BaseMvRxFragment](https://github.com/airbnb/MvRx/blob/master/mvrx/src/main/kotlin/com/airbnb/mvrx/BaseMvRxFragment.kt) or copy its setup code into your base Fragment.
3. Make your base Fragment extend [MvRxView](https://github.com/airbnb/MvRx/blob/master/mvrx/src/main/kotlin/com/airbnb/mvrx/MvRxView.kt)