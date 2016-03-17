Requirements
==
* Minimum supported version: Android API 9 (2.3.1)
> On versions lower than SDK 14, any AdRequest will return a failure.
* Android Support v4
* [Protocol Buffers] [protobuff] v2.5.0 & up.
* **(Recommended)** Google Play Services (Ads) 7.8 for release 1.10 and below
* **(Recommended)** Google Play Services (Ads) 8.1+ for release 1.11 and above

1. Register your App
===
Create your application [**here**] [create_app] (You will need to have an account in order to do that).

2. Adding the SDK to your project
===
- Include the following line in your build.gradle file
```groovy
    compile 'com.inlocomedia.android:android-sdk:1.11.+'
```
- Include the dependencies
```
compile 'com.android.support:support-v4:22.1.+'
compile 'com.google.android.gms:play-services-ads:8.1.0'

// Required for Notification Ads and optional for some additional Ad targeting
compile 'com.google.android.gms:play-services-location:8.1.0'
```

2b. Using Eclipse
---

- Download the latest [*InLocoMedia Android SDK*] [library_project], or clone it at *https://github.com/In-Loco-Media/inlocomedia-android-sdk.git*.

- Select **File > Import**.
- Select **Existing Android Code Into Workspace** and click **Next**.
- Browse to the *inlocomedia-android-sdk/sdk/* folder.
- Click Finish to import the project. You should now see a new project titled *inlocomedia-android-sdk*.

You now have a library project for the InLocoMedia SDK that you can use with one or more application projects.

Add the library to your application project:

- In the Project Explorer, right-click your project and select **Properties**.
- In the category panel on the left side of the dialog, select **Android**.
- In the Library pane, click the **Add** button.
- Select the *inlocomedia-android-sdk* library project and click **OK**.
- In the properties window, click **OK**.

> We use the Android Support Library v4, so if you use it in your project, it may cause conflicts. You can just remove the one from your project, copy yours to our project, or copy ours to your project, which is in your folder libs/android-support-v4.jar.

#### Dependencies 
* Android Support Library v4 *(Already included on the InLocoMedia Android SDK)*
* Google Protocol Buffers v2.5.0 *(Already included on the InLocoMedia Android SDK)*
* Google Play Services SDK (Download [**here**] [google_play_services_doc_install]).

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
Adding the following Activity and Service to your manifest file:
```xml
<application> 
    [...]
    <activity
        android:name="in.ubee.api.ads.AdActivity"
        android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|screenSize|smallestScreenSize"
        android:theme="@style/Theme.UBAdActivity" />

    <service android:name="in.ubee.api.location.LocationService" 
        android:exported="false"/>
</application>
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

        UbeeOptions options = UbeeOptions.getInstance(this); 
        options.setAdsKey("<your_app_id>","<your_app_secret>");
        options.setLogEnabled(true);
        options.setDevelopmentDevices("<Your_device_ids");

        Ubee.init(this, options);
    }
}
```

Testing Integration
===
- After the SDK is initialized, you can check your log, under the tag 'InLocoMedia', for the following message: 
```
To get test ads on this device, call: ubeeOptions.setDevelopmentDevices("<Your_Device_ID>");
```
- Get the value that was given in the field <Your_Device_ID>, and put it in the method as shown above
- That selected device will only show development ads

Your first AdView
===
Include your first AdView to your application, in order to be sure that the integration is successfully finished. 

Do not forget to set it in the development environment as shown above.

``` java
AdView adView = new AdView(context);
adView.setType(AdType.DISPLAY_BANNER_SMALL);
adView.loadAd();
parent.addView(adView);
```

> After that, you shall see the banner on your screen, and it will indicate that the integration is successfully finished.

> If the banner isn't shown, you may look in your app log, under the tag **'InLocoMedia'**, since any issue will be shown there, for any warnings or errors.




Displaying Ads
===
Once you've completed the above steps, you can start displaying ads in your application by following the simple instructions on the ad types below:

1. [**Display Ads**] [display_ads]
2. [**Interstitial Ads**] [interstitial_ads]
3. [**Native Ads**] [native_ads]
43. [**Notification Ads**] [notification_ads]

[native_ads]: Native-Ads-v1
[display_ads]: Display-Ads-v1
[notification_ads]: Notification-Ads-v1
[interstitial_ads]: Interstitial-Ads-v1

Verbose Mode
===
- You can enable the verbose mode by the **setLogEnabled(boolean enabled)** method in the **UbeeOptions**.
- If enabled, all the log messages will be written in the Console with the tag InLocoMedia.
```java
UbeeOptions options = UbeeOptions.getInstance(context); 
options.setLogEnabled(true);
```

Samples
===
* See the Example Project (It's already included on this repository, it's at samples/samples/inlocomedia-ads-example)

Proguard
===
If you obfuscate your code with proguard, remember to put those lines in your proguard file:

```xml

# The library contains references to newer platform versions.
# Don't warn about those in case this app is linking against an older
# platform version. We know about them, and they are safe.

-dontwarn in.ubee.**, com.inlocomedia.**
-keep class in.ubee.**, com.inlocomedia.** { *; }
-keepclassmembers class in.ubee.**, com.inlocomedia.** { *; }

# Support for Android Advertiser ID
-keep class com.google.android.gms.common.GooglePlayServicesUtil {*;}
-keep class com.google.android.gms.ads.identifier.AdvertisingIdClient {*;}
-keep class com.google.android.gms.ads.identifier.AdvertisingIdClient$Info {*;}

# Support for Notification Ads
-keep class com.google.android.gms.location.Geofence { *; }

# Support for ActivityRecognition
-keep class com.google.android.gms.location.ActivityRecognition { *; }
```  

####You can now go back to the [main page](https://github.com/In-Loco-Media/inlocomedia-android-sdk/wiki/#available-advertisements-types) and check our advertisement types

  [google_play_services_doc_install]: http://developer.android.com/google/play-services/setup.html#Install
  [google_play_services_doc]: http://developer.android.com/google/play-services/setup.html
  [framework]: https://s3.amazonaws.com/mobile-api/IOS/1.1/UbeeAPI.framework.zip
  [example_project]: https://github.com/ubee/Ubee-Ads-Example-IOS
  [link_framework_tutorial_image]: https://developer.apple.com/library/ios/technotes/iOSStaticLibraries/Art/buildSettings.png "Linking Framework Example"
  [application_list]: http://accounts.inlocomedia.com/publisher#campanhas

[android_support_library]: http://developer.android.com/tools/support-library/setup.html
[library_project]: https://github.com/in-loco-media/inlocomedia-android-sdk/archive/master.zip
[ads_demo_project]: https://github.com/In-Loco-Media/inlocomedia-android-sdk/tree/master/samples/inlocomedia-ads-example
[create_app]: https://accounts.inlocomedia.com/pt-BR/publishers/applications/new
[protobuff]: https://code.google.com/p/protobuf/


[documentation]: https://github.com/In-Loco-Media/inlocomedia-android-sdk/wiki
[sign_up]: http://inlocomedia.com/
[changelog]: https://github.com/In-Loco-Media/inlocomedia-android-sdk/blob/master/CHANGELOG.md
[protobuff]: https://code.google.com/p/protobuf/