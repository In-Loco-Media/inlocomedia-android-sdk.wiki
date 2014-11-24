Integrating to DFP
===
Follow the next instructions to integrate the InLocoMedia to DFP Mediation in your project:

1. Integrate Ubee SDK
---
Follow the 5 steps in the [Getting Started] (Getting-Started) to integrate the InLocoMedia SDK to your application.

2. Integrate InLocoMedia Adapters
---
The InLocoMedia-Adapters is a library that contains the adapters of the InLocoMedia for the main Ad Mediation Platforms. 

The integration is simple:

 1. Download the latest [**InLocoMedia Adapters Library**] [inlocomedia-adapters-jar];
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

[inlocomedia-adapters-jar]: https://s3.amazonaws.com/mobile-api/Android/Latest/inlocomedia-adapters-admob-v1.2.1.jar