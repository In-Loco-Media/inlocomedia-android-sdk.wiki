Currently not available on the maven repository
====
**Still not available on the Master branch.**

1. Download our repository [**here**][gradle branch]. 
2. On your settings.gradle file, add the following lines
```groovy
include ':ubee-android-sdk'
project(":ubee-android-sdk").projectDir = file("<Path_To_The_SDK>/ubee-android-sdk")
```
3. On your dependencies, add the following line:
```groovy
dependencies {
    [...]
    compile project(':ubee-android-sdk')
}
```

[gradle branch]: https://github.com/ubee/ubee-android-sdk/archive/release/1.3.4-gradle.zip
