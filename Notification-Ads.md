A Notification Ad is a common system notification, the difference is that it is displayed when the user is near a Point Of Interest, even if the application is not running at the time.

Getting Started
---

First you need to create a class that extends of the **NotificationAdReceiver**. This class will receive a **NotificationAd** object when the user clicks on the notification. For this, you have to declare your NotificationReceiver in the AndroidManifest file as the following:

###AndroidManifest.xml
```xml
<application> 
    [...]
    <receiver android:name="<notification_receiver_class>" android:exported="false">
        <intent-filter>
            <action android:name="in.ubee.action.NOTIFICATION_AD" />
            <category android:name="<package_name>" />
        </intent-filter>
    </receiver>
</application>
```

```java
public class NotificationReceiver extends NotificationAdReceiver {

    public void onReceive(Context context, NotificationAd notificationAd) {
    	Intent i = new Intent(context, NotificationActivity.class);
		i.putExtra(NotificationActivity.EXTRA_NOTIFICATION_AD, notificationAd);
		i.addFlags(Intent.FLAG_ACTIVITY_NEW_TASK);
		context.startActivity(i);
	}
}
```

Initialization
---
To Enable/Disable your application to show the Notifications, you just need to call the following method.

```java
Ubee.setNotificationAdsEnabled(Context context, boolean notificationEnabled);
```

> **It is Required** that you set the small icon that will appear on the device status bar. If no valid resource id is set, the default android logo will appear. Check the Customizing Notification AdRequest session below too read how to do it.

> **Warning**: If your app already show other Notifications, do not use the notificationId 8233, because the Ubee SDK already uses this id. 

Notification Reactivation on Device Boot
---
Once your app is registered to show Notification Ads, the Ubee SDK will show the ads even when the app is not running. The SDK will do this until either the *Ubee.setNotificationAdsDisabled(context)* method is called, or the device is turned off.

If the device is restarted, you may want the SDK to keep showing Notification Ads.
To do this, you just need to add the **android.permission.RECEIVE_BOOT_COMPLETED** permission and the **android.intent.action.BOOT_COMPLETED** intent-filter in the NotificationReceiver declaration, in the AndroidManifest file.

Your manifest file will be similar to this:
```xml
<manifest>

    <uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />
    
    <application> 
        <receiver android:name="<notification_receiver_class>" android:exported="false">
            <intent-filter>
                <action android:name="in.ubee.action.NOTIFICATION_AD" />
                <category android:name="<package_name>" />
            </intent-filter>
            
            <intent-filter>
                <action android:name="android.intent.action.BOOT_COMPLETED" />
            </intent-filter>
        </receiver>
    </application>
    
</manifest>
```

Customizing Notification AdRequest
---
Some parameters are customizable for the notification request/exibition. 

- **Notification Icon Resource Id**: This paramater sets the small icon that will be shown on the notification bar. If no icon is set, it will show the default android logo.
    > - Default Value: Android's default launch icon logo

- **Notification Interval In Minutes**: This parameter sets the interval between notifications to be shown on the user device. Use carefully. 
    > - Default Value: 24 hours. 
    > - Minimum Value: 30 minutes.

- **Sound Enabled**: This parameter enable/disable the notification default alarm sound when it is shown.
    > - Default Value: true

- **Vibration Enabled**: This parameter enable/disable the notification default alarm vibration when it is shown.
    > - Default Value: false
    
    > **Warning** this flag requires the ``` <uses-permission android:name="android.permission.VIBRATE" />``` permission.

Usage
---

```java
NotificationAdRequest *request = new NotificationAdRequest

request.setNotificationIconResourceId(iconResourceId);
request.setNoficationIntervalInMinutes(notificationInterval); //1h
request.setSoundEnabled(soundEnabled);
request.setVibrationEnabled(vibrationEnabled);

Ubee.setNotificationAdRequest(request);
```