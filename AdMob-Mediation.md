Mediation is a feature that lets you serve ads to your apps from multiple sources. It helps maximize your Fill Rate sending ad requests to multiple networks to ensure you find the best available network to serve ads. This guide will explain how to use the Mediation from the AdMob network to also request ads from InLocoMedia. 

If you already use AdMob in your app, all you will need to do is initialize our SDK, include our adapters for AdMob network and set the configuration on the AdMob page. 
After that, all calls for each AdUnit configured will also use InLocoMedia ads.

Follow the next instructions to integrate the InLocoMedia SDK using the AdMob Mediation:

1. Integrate InLocoMedia SDK
====
Follow the 5 steps in the [Getting Started] (Getting-Started) to integrate the InLocoMedia SDK to your application.

2. Include InLocoMedia Adapters
===
The InLocoMedia-Adapters is a library that contains the InLocoMedia's adapters for the AdMob mediation.

 - Include the latest adapter in your build.gradle file: 
```groovy
dependencies {
   [...]
   compile 'com.inlocomedia.android:android-admob-adapter:2.3.+'
}
```

3. Add an AdMob Custom Event
===
You will need to repeat the following steps for each Ad Unit you are using on the AdMob. By doing so, you will enable that AdMob's AdUnit to start making request to InLocoMedia.

1. **Sign in** to your [AdMob][admob] account.
2. Click the **Monetize** tab.
3. Under **All apps** on the left-hand side, select the app you want to update.
4. Click **Edit mediation** to the right of the ad unit you want to modify.
5. Click **+ New ad network**.
6. Click **+ Custom event**.
7. Fill the fields with the following attributes:
   - Class Name: **com.inlocomedia.mediation.admob.InLocoMediaAdapter** 
   - Label: **InLocoMedia**
   - **Optional** Parameter: Your InLocoMedia corresponding Ad Unit Id:
```{\"ad_unit_id\": \"<InLocoMediaAdUnit>\" } ```

   ![add_custom_event]
8. Click **Continue**.
9. Allocate traffic by entering an eCPM value for the custom event. Put the recommended values for the specific AdUnit type, one for banners and other for Interstitial.

> If you have problems creating the Custom Event, click [here] [custom_event_guide]

> Remember to set the recommended values for the eCPM, otherwise you may not be able to see a InLocoMedia banner. 

> Ask us the current eCPM here: monetization@inlocomedia.com. 

> The AdUnit isn't necessary if you are using mediation but can be useful if you want to be able to track an Ad on different positions across your application

4. Testing
===
1. Activate the [InLocoMedia develop mode] [testing].
2. Deactivate your AdMob test device, otherwise no mediation call will be made.

    ![admob_deactivate_test]

3. After that, you shall see the InLocoMedia testing banner. At this point, the integration was successfully finished.

5. Proguard
===
Check [here][proguard] for the proguard exceptions that are needed


6. Supported media formats
===
The **InLocoMediaAdapter** supports the following AdMob formats:
- Standard Banner
- Large Banner
- IAB Full-Size Banner
- IAB Leaderboard
- Smart Banner
- InterstitialAd


Compatibility
===
If you are having trouble, verify if you are using the correct mediation version for the current SDK you are using


|     Mediation Version     |       SDK Version       |
|---------------------------|-------------------------|
|           2.3.0           |        2.+              |
|           2.2.0           |        2.+              |
|           2.1.0           |        2.+              |
|           2.0.0           |        2.+              |
|           1.4.1           |        1.10.+           |
|           1.2.4           |        1.8~1.9.3        |
|       1.2.1 ~ 1.2.3       |        1.7~1.7.7        |

[1.2.1]: https://s3.amazonaws.com/mobile-api/Android/InLocoMedia-Mediation/v1.2.1/inlocomedia-adapters-admob-1.2.1.jar
[1.2.3]: https://s3.amazonaws.com/mobile-api/Android/InLocoMedia-Mediation/v1.2.3/inlocomedia-adapters-admob-1.2.3.jar
[1.2.4]: https://s3.amazonaws.com/mobile-api/Android/InLocoMedia-Mediation/v1.2.4/inlocomedia-adapters-admob-1.2.4.jar
[1.3.0]: https://s3.amazonaws.com/mobile-api/Android/InLocoMedia-Mediation/1.3/inlocomedia-adapters-admob-1.3.0.jar
[1.4.1]: https://s3.amazonaws.com/mobile-api/Android/InLocoMedia-Mediation/1.4/1.4.1/inlocomedia-adapters-admob-1.4.1.jar
[1.4.1]: https://s3.amazonaws.com/mobile-api/Android/InLocoMedia-Mediation/1.4/1.4.1/inlocomedia-adapters-admob-1.4.1.jar
[2.0.0]: http://jcenter.bintray.com/com/inlocomedia/android/android-admob-adapter/2.0.0/android-admob-adapter-2.0.0.jar
[2.1.0]: https://s3.amazonaws.com/mobile-api/Android/v2/Release+Files/2.2/2.2.0/android-admob-adapter-2.1.0.jar
[2.2.0]: http://central.maven.org/maven2/com/inlocomedia/android/android-admob-adapter/2.2.0/android-admob-adapter-2.2.0.jar


[add_custom_event]: https://s3.amazonaws.com/mobile-api/Unity/Documentation/add_custom_event_unity.png
[admob_deactivate_test]: https://s3.amazonaws.com/mobile-api/Android/v1.7/Documentation/admob_deactivate_test.png
[custom_event_guide]: https://developers.google.com/admob/android/custom-events
[proguard]: https://github.com/In-Loco-Media/inlocomedia-android-sdk/wiki/Getting-Started#proguard
[admob]: https://apps.admob.com/
[testing]: https://github.com/In-Loco-Media/inlocomedia-android-sdk/wiki/Getting-Started#testing-integration

[latest_library]: https://oss.sonatype.org/content/groups/staging/com/inlocomedia/android/android-admob-adapter/2.0.0/android-admob-adapter-2.0.0.jar