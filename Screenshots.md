### Basic screenshot

Screenshot using UIautomator, appending it to step, it was executed in.

```kotlin
@Test
fun test() {
    Screenshot.deviceScreenshot("screenshot_name")
}
```

### Failshot Rule
You can use `FailshotRule` to capture a screenshot in case of `Throwable` during test
```kotlin
class MyTest {

    @Rule
    @JvmField
    val failshot = FailshotRule()

    // ...
}
```
