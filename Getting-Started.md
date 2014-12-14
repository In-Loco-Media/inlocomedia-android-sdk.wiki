1. Register your App
---
Create your application [**here**] [create_app] (You will need to have an account to do that).

2. Download SDK and Dependencies
---
Download the latest [*InLocoMedia Android SDK*] [library_project]. Or clone it at *https://github.com/In-Loco-Media/inlocomedia-android-sdk.git*.

#### Dependencies 
- Android Support Library v4 *(Already included on the InLocoMedia Android SDK)*
- Google Protocol Buffers v2.5.0 *(Already included on the InLocoMedia Android SDK)*
- Google Play Services SDK (Download [**here**] [google_play_services_doc_install]).

3. Integrating SDK
---
### Eclipse:
1. Select **File > Import**.
2. Select **Existing Android Code Into Workspace** and click **Next**.
3. Browse to the *inlocomedia-android-sdk* folder.
4. Click Finish to import the project. You should now see a new project titled *inlocomedia-android-sdk*.

You now have a library project for the InLocoMedia SDK that you can use with one or more application projects.

Add the library to your application project:

1. In the Project Explorer, right-click your project and select **Properties**.
2. In the category panel on the left side of the dialog, select **Android**.
3. In the Library pane, click the **Add** button.
4. Select the *ubee-android-sdk* library project and click **OK**.
5. In the properties window, click **OK**.

> We use the Android Support Library v4, so if you use it in your project, it may cause conflict. You can just remove the one from your project, which is on your folder libs/android-support-v4.jar

### Android Studio:
Currently not available on the maven repository.

1. On your *settings.gradle* file, add the following lines:
 ```groovy
 include ':inlocomedia-android-sdk'
 project(":inlocomedia-android-sdk").projectDir = file("<Path_To_The_SDK>/inlocomedia-android-sdk")
 ```
 > If you don't have it the settings.gradle, just create it on the root of your project

2. In the *dependencies* section of your *build.gradle* file, add the following line:
 ```groovy
 dependencies {
     [...]
     compile project(':inlocomedia-android-sdk')
 }
 ```

### AndroidManifest.xml
Add the following permissions to your manifest file:
```xml
<manifest>
    <!-- These permissions are mandatory to run the SDK -->
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
    <uses-permission android:name="android.permission.CHANGE_WIFI_STATE" />
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />

    <!-- This permissions is optional. It allow the SDK to write it's temporary data on the external storage instead of the application internal memory. -->
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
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

4. Integrating Google Play Services SDK
---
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

5. Initializating SDK
---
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
        options.setDevelopmentEnvironment(false); //Set to true for development

        Ubee.init(this, options);
    }
}
```

Enable development
---
- You can enable the development mode by the **setDevelopmentEnvironment(boolean enabled)** method in the **UbeeOptions**.
- If enabled, the server will send only test banners.
```java
UbeeOptions options = UbeeOptions.getInstance(context); 
options.setDevelopmentEnvironment(true);
```  

Verbose Mode
---
- You can enable the verbose mode by the **setLogEnabled(boolean enabled)** method in the **UbeeOptions**.
- If enabled, all the log messages will be written in the Console with the tag InLocoMedia.
```java
UbeeOptions options = UbeeOptions.getInstance(context); 
options.setLogEnabled(true);
```  

Advertisement Types
===
Currently, the SDK offers 4 types of mobile advertisement:

1. [**Display Ads**] [display_ads]
2. [**Native Ads**] [native_ads]
3. [**Notification Ads**] [notification_ads]
4. [**Interstitial Ads**] [interstitial_ads]

[native_ads]: Native-Ads
[display_ads]: Display-Ads
[notification_ads]: Notification-Ads
[interstitial_ads]: Interstitial-Ads

Sample
---
* View the example project [**here**] [ads_demo_project]

Proguard
---
If you ofuscate your code with proguard, remember to put those lines in your proguard.cfg file:

```xml

# The library contains references to newer platform versions.
# Don't warn about those in case this app is linking against an older
# platform version.  We know about them, and they are safe.
-dontwarn in.ubee.**
-dontwarn com.inlocomedia.**

-keep public class in.ubee.**
-keepclassmembers public class in.ubee.* {
    *;
}

-keep public class com.inlocomedia.**
-keepclassmembers public class com.inlocomedia.* {
    *;
}

-keep public class com.google.android.gms.common.GooglePlayServicesUtil, com.google.android.gms.ads.identifier.** {
    *;
}

-keepclassmembers public class com.google.android.gms.common.GooglePlayServicesUtil, com.google.android.gms.ads.identifier.** {
	*;
}
```  

####You can now go back to the [main page](https://github.com/In-Loco-Media/inlocomedia-android-sdk/wiki#available-advertisements-types) and check our advertisement types

  [google_play_services_doc_install]: http://developer.android.com/google/play-services/setup.html#Install
  [google_play_services_doc]: http://developer.android.com/google/play-services/setup.html
  [framework]: https://s3.amazonaws.com/mobile-api/IOS/1.1/UbeeAPI.framework.zip
  [example_project]: https://github.com/ubee/Ubee-Ads-Example-IOS
  [create_app]: http://ads.ubee.in/publisher/application/new
  [link_framework_tutorial_image]: https://developer.apple.com/library/ios/technotes/iOSStaticLibraries/Art/buildSettings.png "Linking Framework Example"
  [application_list]: http://accounts.inlocomedia.com/publisher#campanhas

[android_support_library]: http://developer.android.com/tools/support-library/setup.html
[library_project]: https://github.com/in-loco-media/inlocomedia-android-sdk/archive/master.zip
[ads_demo_project]: https://github.com/ubee/ubee-ads-example
[create_app]: http://accounts.inlocomedia.com/publisher/application/new
  