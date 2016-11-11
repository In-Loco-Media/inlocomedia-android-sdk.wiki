Data Collecting
---
**This section is intended only for those who will enable only the data collection mode, without the usage of ads.**

Integration:
---
* Follow the first 5 steps on the [Getting Started](Getting-Started) section.
* Remember to include Google Play Service location dependency as it is required for this mode.
```groovy
    compile 'com.google.android.gms:play-services-location:9.6.0'
```
* Enable the SDK verbose mode as shown [here] (Getting-Started#verbose-mode).
* With the log enabled, check if the following message, under the InLocoMedia tag, is shown on your LogCat.
```
InLocoMedia: Location Received
```

> Remember to check if there is any warning or error message also under the InLocoMedia tag, since anything missing or unadvised will be shown there.

Toggling Data Collection
---

Starting with version 2.4.3, it is possible to opt in or out of the background data collection mode at any time. The data collection mode is turned on by default. It is possible to set or check the data collection status before initializing the SDK, or at any time using these functions:
```java
// before initializing SDK
InLocoMediaOptions options = InLocoMediaOptions.getInstance(context);
options.setDevelopmentDevices(<your_device_id>);
options.setLogEnabled(true | false);
options.setAdsKey(<your_app_key>);
options.setLocationTrackingEnabled(true | false);

// Initializing the InLocoMedia SDK. Put this on your first activity
InLocoMedia.init(this, options);

// after initializing SDK
InLocoMedia.setLocationTrackingEnabled(true | false);

// check data collection mode
boolean enabled = InLocoMedia.isLocationTrackingEnabled(context);
```

Recommended Additional Steps: 
---

After starting the SDK, it will monitor the user position until the device is turned off or you disable it.
If the device is restarted, you may want the SDK to restart itself. To do this, you just need to add the android.permission.RECEIVE_BOOT_COMPLETED permission and the android.intent.action.BOOT_COMPLETED intent-filter in the NotificationReceiver declaration, in the AndroidManifest file.

Your manifest file will be similar to this:
```xml
<application> 
    [...]
    <manifest>

        <uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />

        <application> 
            <receiver android:name="com.inlocomedia.android.InLocoMediaReceiver" android:exported="false" >
                <intent-filter>
                    <action android:name="android.intent.action.BOOT_COMPLETED" />
                </intent-filter>
            </receiver>
        </application>

    </manifest>
</application>
```