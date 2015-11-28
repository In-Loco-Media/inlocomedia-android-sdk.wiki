Integrating to DFP
===
Follow the next instructions to integrate the InLocoMedia to DFP Mediation in your project:

1. Integrate InLocoMedia SDK
---
Follow the 5 steps in the [Getting Started] (Getting-Started) to integrate the InLocoMedia SDK to your application.

2. Integrate InLocoMedia Adapters
---
The InLocoMedia-Adapters is a library that contains the adapters of the InLocoMedia for the main Ad Mediation Platforms. 

The integration is simple:

 1. Download the latest [**InLocoMedia Adapters Library**] [latest_library];
 2. Put the **inlocomedia-adapters-admob-[version].jar** in the ***libs*** folder of your Android project.

3. Configuring the DFP
---
Select the intended ad type to continue the integration:
- [**Fixed-Size Banner**](DFP-Fixed-Size-Banner)
- [**Smart Banner**](DFP-Smart-Banner)
- [**Interstitial**](DFP-Interstitial)

Proguard
---

If you ofuscate your code with proguard, remember to put those lines in your proguard.cfg file:
```xml
-keep public class in.ubee.**
-keepclassmembers public class in.ubee.* {
    *;
}

-keep public class com.inlocomedia.**
-keepclassmembers public class com.inlocomedia.* {
    *;
}
```  

Compatibility
===
If you are having trouble, verify if you are using the correct mediation version for the current SDK you are using


|     Mediation Version     |       SDK Version       |
|---------------------------|-------------------------|
|           [1.4.0]         |        1.11.+           |
|           [1.3.0]         |        1.10.+           |
|           [1.2.4]         |        1.8~1.9.3        |
|       [1.2.1] ~ [1.2.3]   |        1.7~1.7.7        |

[1.2.1]: https://s3.amazonaws.com/mobile-api/Android/InLocoMedia-Mediation/v1.2.1/inlocomedia-adapters-admob-1.2.1.jar
[1.2.3]: https://s3.amazonaws.com/mobile-api/Android/InLocoMedia-Mediation/v1.2.3/inlocomedia-adapters-admob-1.2.3.jar
[1.2.4]: https://s3.amazonaws.com/mobile-api/Android/InLocoMedia-Mediation/v1.2.4/inlocomedia-adapters-admob-1.2.4.jar
[1.3.0]: https://s3.amazonaws.com/mobile-api/Android/InLocoMedia-Mediation/1.3/inlocomedia-adapters-admob-1.3.0.jar
[1.4.0]: https://s3.amazonaws.com/mobile-api/Android/InLocoMedia-Mediation/1.4/inlocomedia-adapters-admob-1.4.0.jar
[latest_library]: https://s3.amazonaws.com/mobile-api/Android/InLocoMedia-Mediation/1.4/inlocomedia-adapters-admob-1.4.0.jar