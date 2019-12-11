_Available from 2.0.0-alpha1 release_

The mock printer generates Kotlin code that represents the State values for each of your view models.

## Usage
To allow mocks to work, first make sure you have enabled them from your Application:
```kotlin
MvRxMocks.install(applicationContext)
```

Then open up your debug device to the screen whose State you'd like to copy, connect your device to your computer via adb, and then run the [MvRxMockPrinter](https://github.com/airbnb/MvRx/blob/eli-mock_execute/mock_generation/MvRxMockPrinter) executable.

For more details on this tool, see [the README](https://github.com/airbnb/MvRx/blob/eli-mock_execute/mock_generation/MvRxMockPrinter)

### Arguments
Pass the -h flag to get help and see all available arguments to the script ./MvRxMockPrinter -h

These arguments allow you to control where the generated state is copied to, what view models or fragments it targets, and how lists and strings are handled.