Original [Steps](https://github.com/allure-framework/allure1/wiki/Steps) reworked:
* No more aspects required, `step` is an expression
* Name required, but not limited with const value as in annotations

You can use steps in DSL style anywhere in test method:
```kotlin
@Test
fun test() {
    step("First Step") {
        ...
    }
    step("Second Step") {
        ...
        myStep("Param") // Steps can be nested
    }
}

// Steps are expressions
fun myStep(param: String) = step("Do something with $param") {
    ...
}
```
