Soft Assertion can be used to continue test execution in case of minor assertion.

`SoftAssert` reports assertion inside [Step](Steps) it occured in.

**SoftAssert marks test passed, result seen only in report**

DSL-style:
```kotlin
fun myStep() = step("MyStep") {
    softly {
        checkThat("FirstAssert", true, IsEqual(false))
    }
}
```