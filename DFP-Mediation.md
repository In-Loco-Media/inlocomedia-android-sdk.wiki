Integrating to DFP
===
Follow the next instructions to integrate the InLocoMedia to DFP Mediation in your project:

1. Integrate InLocoMedia SDK
---
Follow the 5 steps in the [Getting Started] (Getting-Started) to integrate the InLocoMedia SDK to your application.

2. Integrate InLocoMedia Adapters
---
The InLocoMedia-Adapters is a library that contains the InLocoMedia's adapters for the DFP mediation.

 - Include the latest adapter in your build.gradle file: 
```groovy
dependencies {
   [...]
   compile 'com.inlocomedia.android:android-admob-adapter:2.3.+'
}
```
3. Configuring the DFP
---
Select the intended ad type to continue the integration:
- [**Fixed-Size Banner**](DFP-Fixed-Size-Banner)
- [**Smart Banner**](DFP-Smart-Banner)
- [**Interstitial**](DFP-Interstitial)

Compatibility
===
If you are having trouble, verify if you are using the correct mediation version for the current SDK you are using

|     Mediation Version     |       SDK Version       |
|---------------------------|-------------------------|
|           [2.2.0]         |        2.+              |
|           [2.1.0]         |        2.+              |
|           [2.0.0]         |        2.+              |
|           [1.4.1]         |        1.10.+           |
|           [1.2.4]         |        1.8~1.9.3        |
|       [1.2.1] ~ [1.2.3]   |        1.7~1.7.7        |

[1.2.1]: https://s3.amazonaws.com/mobile-api/Android/InLocoMedia-Mediation/v1.2.1/inlocomedia-adapters-admob-1.2.1.jar
[1.2.3]: https://s3.amazonaws.com/mobile-api/Android/InLocoMedia-Mediation/v1.2.3/inlocomedia-adapters-admob-1.2.3.jar
[1.2.4]: https://s3.amazonaws.com/mobile-api/Android/InLocoMedia-Mediation/v1.2.4/inlocomedia-adapters-admob-1.2.4.jar
[1.3.0]: https://s3.amazonaws.com/mobile-api/Android/InLocoMedia-Mediation/1.3/inlocomedia-adapters-admob-1.3.0.jar
[1.4.1]: https://s3.amazonaws.com/mobile-api/Android/InLocoMedia-Mediation/1.4/1.4.1/inlocomedia-adapters-admob-1.4.1.jar
[2.0.0]: http://jcenter.bintray.com/com/inlocomedia/android/android-admob-adapter/2.0.0/android-admob-adapter-2.0.0.jar
[2.1.0]: https://s3.amazonaws.com/mobile-api/Android/v2/Release+Files/2.2/2.2.0/android-admob-adapter-2.1.0.jar
[2.2.0]: http://central.maven.org/maven2/com/inlocomedia/android/android-admob-adapter/2.2.0/android-admob-adapter-2.2.0.jar