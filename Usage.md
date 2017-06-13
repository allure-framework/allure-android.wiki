### Configure
#### Gradle
Add to: _app/build.gradle_
```gradle
apply plugin: 'kotlin-android'

dependencies {
    androidTestCompile "ru.tinkoff.allure_android:allure-android:2.1.0@aar"
    androidTestCompile "ru.tinkoff.allure_android:allure-common:2.1.0"
    androidTestCompile "ru.tinkoff.allure_android:allure-model:2.1.0"

    androidTestCompile "org.jetbrains.kotlin:kotlin-stdlib:1.1.2-4"
    androidTestCompile "junit:junit:4.12"
    androidTestCompile "com.android.support.test.uiautomator:uiautomator-v18:2.1.2"
}

android {
    defaultConfig {
        testInstrumentationRunner "ru.tinkoff.allure_android.AllureMultiDexRunner"
    }
}

```

### Pull
Just use comandline tools from Android sdk:
```shell 
adb pull /sdcard/allure-results
```

### Generate Report
See [Allure Docs](https://docs.qameta.io/allure/2.0/#_reporting)