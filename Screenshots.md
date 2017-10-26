### Basic screenshot

Screenshot using UIautomator, appending it to step, it was executed in.

```kotlin
@Test
fun test() {
    deviceScreenshot("screenshot_name")
}
```

### Failshot Rule
You can use `FailshotRule` to capture a screenshot in case of `Throwable` during test
```kotlin
class MyTest {

    @get:Rule
    val failshot = FailshotRule()

    // ...
}
```
