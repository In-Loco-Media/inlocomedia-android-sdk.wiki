Requirements
==
* Minimum supported version: Android API 9 (2.3.1)

> On versions lower than SDK 14, any AdRequest will return a failure.

* Android Support v4
* [Protocol Buffers] [protobuff] v2.6.1 & up.
* Google Play Services (Ads) 8.1+
* **(Recommended)** Google Play Services (Location) 8.1+

1. Register your App
===
Create your application [**here**] [create_app] (You will need to have an account in order to do that).

2. Adding the SDK to your project
===
- Include the following line in your build.gradle file
```groovy
dependencies {

    // Required
    compile 'com.inlocomedia.android:android-sdk:2.1.+'

    // Required
    compile 'com.android.support:support-v4:23.1.1'

    // Required: Access GooglePlayServices advertising id
    compile 'com.google.android.gms:play-services-ads:8.4.0'

    // Required for Notification Ads.
    // Recommended for additional Ad targeting
    compile 'com.google.android.gms:play-services-location:8.4.0'
}
```

3. Update your AndroidManifest.xml
===
 
Add the following permissions to your manifest file:
```xml
<manifest>
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
    <uses-permission android:name="android.permission.CHANGE_WIFI_STATE" />
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />

    <!-- Optional for additional targeting -->
    <uses-permission android:name="com.google.android.gms.permission.ACTIVITY_RECOGNITION" />

</manifest>
```

4. Include Google Play Services SDK
===
Add the Google Play Services SDK to your application project.

```xml
<application> 
    [...]
    <meta-data
        android:name="com.google.android.gms.version"
        android:value="@integer/google_play_services_version" />
</application>
```

> If you need some help, see the official [**documentation**] [google_play_services_doc] to integrate the Google Play Services SDK.

5. Initializing
===
You will need to use your application id (app_id) and secret (app_secret) that you received when you created your application [**here**] [application_list].
Just add the lines below in the onCreate method of your main activity:
```java

public class MainActivity extends Activity {

    @Override
    public void onCreate(final Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        InLocoMediaOptions options = InLocoMediaOptions.getInstance(this); 
        options.setAdsKey(<Your_App_Id>");
        options.setLogEnabled(true);
        options.setDevelopmentDevices("<Your_device_ids");

        InLocoMedia.init(this, options);
    }
}
```
You can now run your application in other to insure that there were no errors on the steps above.


6. Enable your test device
===
- After the SDK is initialized, you can check your log, under the tag 'InLocoMedia', for the following message: 
```
To get test ads on this device, call: options.setDevelopmentDevices("<Your_Device_ID>");
```
- Get the value that was given in the field **"Your_Device_ID"**, and put it in the method as shown above
- That selected device will only show testing ads, use it to avoid showing real ads while you are developing your app
- Any error in the steps above will be shown on the logcat with the tag 'InLocoMedia'

Your first Ad
===
We will now include an InterstitialAd in your application in order to be sure that the integration is successfully finished. 

- **(Optional)** Create your AdUnit for the InterstitialAd [here] [new_ad_unit]
- Put the code bellow in the activity you want to show the Ad to do this test

``` java
InterstitialAd interstitialAd = new InterstitialAd(context);
interstitialAd.setInterstitialAdListener(new InterstitialAdListener() {

    @Override
    public void onAdReady(final InterstitialAd ad) {
        ad.show();
    }
    
    @Override
    public void onAdError(InterstitialAd ad, AdError error) {
        Log.w("InLocoMedia", "Your interstitial has failed with error: " + error);
    }
});

AdRequest adRequest = new AdRequest();
adRequest.setAdUnitId("<Your Ad Unit created on the link above>");
interstitialAd.loadAd(adRequest);
```

**You will see the InterstitialAd on your screen, and it will indicate the integration is successfully finished. You can now remove the code above and proceed to create the ads you will use on your application by following the next steps**

> If you already use other AdNetwork and will use ads through Mediation, you can now follow to your [mediation page] [mediations]

> **If the Interstitial isn't shown, you may look in your app log, under the tag 'InLocoMedia', since any issue will be shown there, for possible warnings or errors.**


Displaying Ads
===
Once you've completed the above steps, you can start displaying ads in your application by following the simple instructions for each ad type below:

1. [**Display Ads**] [display_ads]
2. [**Interstitial Ads**] [interstitial_ads]
3. [**Native Ads**] [native_ads]
4. [**Notification Ads**] [notification_ads]

Verbose Mode
===
- You can enable the verbose mode by the **setLogEnabled(boolean enabled)** method in the **InLocoMediaOptions**.
- If enabled, all the log messages will be written in the Console with the tag InLocoMedia.
```java
InLocoMediaOptions options = InLocoMediaOptions.getInstance(context); 
options.setLogEnabled(true);
```

Samples
===
* See the Example Project (It's already included on this repository, it's at samples/samples/inlocomedia-ads-example)

[google_play_services_doc_install]: http://developer.android.com/google/play-services/setup.html#Install
[google_play_services_doc]: http://developer.android.com/google/play-services/setup.html
[framework]: https://s3.amazonaws.com/mobile-api/IOS/1.1/UbeeAPI.framework.zip
[example_project]: https://github.com/ubee/Ubee-Ads-Example-IOS
[link_framework_tutorial_image]: https://developer.apple.com/library/ios/technotes/iOSStaticLibraries/Art/buildSettings.png "Linking Framework Example"
[application_list]: https://accounts.inlocomedia.com/pt-BR/publishers

[android_support_library]: http://developer.android.com/tools/support-library/setup.html
[library_project]: https://github.com/in-loco-media/inlocomedia-android-sdk/archive/master.zip
[ads_demo_project]: https://github.com/In-Loco-Media/inlocomedia-android-sdk/tree/master/samples/inlocomedia-ads-example
[create_app]: https://accounts.inlocomedia.com/pt-BR/publishers/applications/new
[protobuff]: https://code.google.com/p/protobuf/
[mediations]: https://github.com/In-Loco-Media/inlocomedia-android-sdk/wiki#ad-mediation-platforms
[native_ads]: Native-Ads
[display_ads]: Display-Ads
[notification_ads]: Notification-Ads
[interstitial_ads]: Interstitial-Ads
[documentation]: https://github.com/In-Loco-Media/inlocomedia-android-sdk/wiki
[sign_up]: http://inlocomedia.com/
[changelog]: https://github.com/In-Loco-Media/inlocomedia-android-sdk/blob/master/CHANGELOG.md
[protobuff]: https://code.google.com/p/protobuf/
[new_ad_unit]: https://accounts.inlocomedia.com/pt-BR/publishers/applications/ad_units/new