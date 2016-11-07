Integration to MoPub
===
Follow the next instructions to integrate the InLocoMedia to MoPub Mediation in your project:

> Supporting Banner, Native and Interstitial mediation

1. Integrate InLocoMedia SDK
---
Follow the 5 steps in the [Getting Started] (Getting-Started) to integrate the InLocoMedia SDK to your application.

2. Integrate InLocoMedia Adapters
---
The InLocoMedia-Adapters is a library that contains the adapters of the InLocoMedia for the main Ad Mediation Platforms. 
2. Include InLocoMedia Adapters
===
The InLocoMedia-Adapters is a library that contains the InLocoMedia's adapters for the MoPub mediation.

 - Include the latest adapter in your build.gradle file: 
```groovy
dependencies {
   [...]
   compile 'com.inlocomedia.android:android-mopub-adapter:2.3.+'
}
```
3. Include a New Network
--
Add a new Network in the MoPub Web Interface. You must create a new network for each Banner Ad size.

- ### Go to **Networks** on the main menu

 ![mopub_1]

- ### Press **Add a Network** 

 ![mopub_2] 

- ### On the pop up that appears, select **Custom Native Network**

 ![mopub_3] 

- ### Type the network name on the title 

 ![mopub_4]

- ### Set the Classes for Interstitial, Native and Banner Ad and press 'Save Selection'

**Interstitial**: com.inlocomedia.mediation.mopub.InLocoMediaInterstitialAdapter

**Native**: com.inlocomedia.mediation.mopub.InLocoMediaNativeAdapter

**Banner**: com.inlocomedia.mediation.mopub.InLocoMediaBannerAdapter (add sizes in the Custom Event Class Data field)

_Optional_: Set the Ad Unit Id for each creative in this format: {"ad_unit_id":"< Your AdUnitId Here >"}

 ![mopub_5]

- ### Select to set custom eCPM for each AdUnit and press 'Save Selection' then press 'Go to Network Detail page'.

 ![mopub_6]

- ### Select 'Segment and Line Items' and click on 'Global Segment'.
 
 ![mopub_7]

- ### Set the eCPM for Native, Banner and Interstitial as shown below. Ask us the current eCPM here: monetization@inlocomedia.com. 

 ![mopub_8]

4. Proguard
---
Check [here][proguard] for the proguard exceptions that are needed

Compatibility
===
If you are having trouble, verify if you are using the correct mediation version for the current SDK you are using


|     Mediation Version     |       SDK Version       |
|---------------------------|-------------------------|
|    [2.2.0] \(MoPub v4.8\) |        2.+              |
|    [2.1.0]                |        2.+              |
|    [2.0.0]                |        2.+              |
|    [1.4.2] \(MoPub v4\)   |        1.11+            |
|    [1.3.0] \(MoPub v3\)   |        1.10+            |
|           [1.2.4]         |        1.8~1.9.3        |
|           [1.2.3]         |        1.7~1.7.7        |

[1.2.3]: https://s3.amazonaws.com/mobile-api/Android/InLocoMedia-Mediation/v1.2.3/inlocomedia-adapters-mopub-1.2.3.jar
[1.2.4]: https://s3.amazonaws.com/mobile-api/Android/InLocoMedia-Mediation/v1.2.4/inlocomedia-adapters-mopub-1.2.4.jar
[1.3.0]: https://s3.amazonaws.com/mobile-api/Android/InLocoMedia-Mediation/1.3/inlocomedia-adapters-mopub-1.3.0.jar
[1.4.2]: https://s3.amazonaws.com/mobile-api/Android/InLocoMedia-Mediation/1.4/1.4.2/inlocomedia-adapters-mopub-1.4.2.jar
[2.0.0]: http://jcenter.bintray.com/com/inlocomedia/android/android-mopub-adapter/2.0.0/android-mopub-adapter-2.0.0.jar
[2.1.0]: https://s3.amazonaws.com/mobile-api/Android/v2/Release+Files/2.2/2.2.0/android-mopub-adapter-2.1.0.jar
[2.2.0]: https://oss.sonatype.org/content/groups/staging/com/inlocomedia/android/android-mopub-adapter/2.2.0/android-mopub-adapter-2.2.0.jar

[add_order]: https://s3.amazonaws.com/mobile-api/Android/v1.7/Documentation/mopub/mopub_add_order.png
[add_order_1]: https://s3.amazonaws.com/mobile-api/Android/v1.7/Documentation/mopub/mopub_add_order_1.png
[add_order_2]: https://s3.amazonaws.com/mobile-api/Android/v1.7/Documentation/mopub/mopub_add_order_2.png
[add_order_3]: https://s3.amazonaws.com/mobile-api/Android/v1.7/Documentation/mopub/mopub_add_order_3.png
   
[proguard]: https://github.com/In-Loco-Media/inlocomedia-android-sdk/wiki/Getting-Started#proguard
[mopub_1]: https://s3.amazonaws.com/mobile-api/Android/1.11/Documentation/mopub_mediation_1.png
[mopub_2]: https://s3.amazonaws.com/mobile-api/Android/1.11/Documentation/mopub_mediation_2.png
[mopub_3]: https://s3.amazonaws.com/mobile-api/Android/1.11/Documentation/mopub_mediation_3.png
[mopub_4]: https://s3.amazonaws.com/mobile-api/Android/1.11/Documentation/mopub_mediation_4.png
[mopub_5]: https://s3.amazonaws.com/mobile-api/Android/v2/Documentation/Mopub+Ad+Unit.png
[mopub_6]: https://s3.amazonaws.com/mobile-api/Android/1.11/Documentation/mopub_mediation_6.png
[mopub_7]: https://s3.amazonaws.com/mobile-api/Android/1.11/Documentation/mopub_mediation_7.png
[mopub_8]: https://s3.amazonaws.com/mobile-api/Android/1.11/Documentation/mopub_mediation_8.png