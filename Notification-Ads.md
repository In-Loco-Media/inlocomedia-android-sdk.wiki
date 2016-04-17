A Notification Ad is a common system notification, the difference is that it is displayed when the user is near a Point Of Interest, even if the application is not running at the time.

Getting Started
---

Check in our [Getting Started][getting_started] if all the required steps for NotificationAds are included.

> Warning: GooglePlayService dependency is required 'com.google.android.gms:play-services-location:8.1.+'

> Warning: FineLocation is required 'android.permission.ACCESS_FINE_LOCATION'

You need to register our BroadcastReceiver in your AndroidManifest.xml file.
Once your app is registered to show Notification Ads, the sdk will show the ads even when the app is not running. The SDK will do this until either the *InLocoMedia.setNotificationAdEnabled(activity, false)* method is called, or the device is turned off.

If the device is restarted, you may want the SDK to keep showing Notification Ads.
To do this, you just need to add the **android.permission.RECEIVE_BOOT_COMPLETED** permission and the **android.intent.action.BOOT_COMPLETED** intent-filter in the NotificationReceiver declaration, in the AndroidManifest file.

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

When the notification is clicked, an intent will be dispatched containing the action that was set at the time of the campaign creation, and you will need a listener for that action.

Example: (To listen to our demonstration ad, the one that is shown on the development mode):
```xml
 <activity
       android:name="<Your_Activity>" >

      <intent-filter >
                <category android:name="android.intent.category.DEFAULT" />
                <action android:name="android.intent.action.VIEW" />
                <data android:scheme="ubee" 
                      android:host="inlocomedia.com" />
      </intent-filter>
  </activity>
```

```java
public class <Your_Activity> extends Activity {

    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);	
        // URI set the campaign creation
        Uri uri = getIntent().getData();
}
```

Initialization
---
To Enable/Disable your application to show the Notifications, you just need to call the following method.

```java
InLocoMedia.setNotificationAdEnabled(Activity activity, boolean notificationEnabled);
```

> **It is Required** that you set the small icon that will appear on the device status bar. If no valid resource id is set, the default android logo will appear. Check the Customizing Notification AdRequest session below to read how to do it.

> **Warning**: If your app already shows other Notifications, do not use the notificationId 8233, because the sdk already uses this id. 

Notification Reactivation on Device Boot
---
Once your app is registered to show Notification Ads, the sdk will show the ads even when the app is not running. The SDK will do this until either the *InLocoMedia.setNotificationAdEnabled(activity, false)* method is called, or the device is turned off.

If the device is restarted, you may want the SDK to keep showing Notification Ads.
To do this, you just need to add the **android.permission.RECEIVE_BOOT_COMPLETED** permission and the **android.intent.action.BOOT_COMPLETED** intent-filter in the NotificationReceiver declaration, in the AndroidManifest file.

Your manifest file will be similar to this:
```xml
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
```

Testing
---
Set the SDK in development mode.

When you activate Ads for the first time you should receive a new Testing Notification if the integration was successful.

- [Enabling development mode][dev_mode]

> If you want to test again, just deactivate/activate the notification and a new one will be requested. 

Custom Actions Before Presenting Notifications
---

In order to have access to the Notification ad, it is necessary to register a broadcast receiver in your manifest file. It will receive an intent with the id of the notification that is ready. It is possible to access the notification data to evaluate if the notification is of interest, show it to the user or simply discard the notification ad.

Example (YourReceiver class listens to the **com.inlocomedia.android.ads.actions.NOTIFICATION_READY** broadcast):
```java
public class <YourReceiver> extends BroadcastReceiver {

    public static final String NOTIFICATION_EXTRA_ID = "NOTIFICATION_EXTRA_ID";

    @Override
    public void onReceive(final Context context, final Intent intent) {

        if (intent.getAction().equals(AdActions.ACTION_NOTIFICATION_READY)) {

            Bundle extras = intent.getExtras();
            String id = extras.getString(NOTIFICATION_EXTRA_ID);
            if (id != null) {
                
                // Just shows the notification to the app user
                InLocoMedia.showNotificationById(context, id);
                
                // Recover notification data
                NotificationAdResponse response = InLocoMedia.getNotificationById(context, id);
                
                // Discard notification
                InLocoMedia.discardNotificationById(context, id);
            }
        }
    }
}
```

```xml
<receiver android:name="<YourReceiver>"
          android:exported="false" >
            <intent-filter>
                <category android:name="android.intent.category.DEFAULT" />
                <action android:name="com.inlocomedia.android.ads.actions.NOTIFICATION_READY"/>
            </intent-filter>
</receiver>
```

If you only want to listen to the notifications sent, there is no need to implement and register the broadcast receiver. You can implement just the listener for the campaign creation action. The broadcast reporting that the notification is ready will not be sent, and the notification will be automatically shown when ready.

Audio and Sound Alerts
---

- When creating a campaign, you can opt to enable audio and vibration alerts when the notification is received
   ![notifications_enable_audio_and_vibration]

   > **Warning** this flag requires the ``` <uses-permission android:name="android.permission.VIBRATE" />``` permission.

Customizing Notification AdRequest
---

Some parameters are customizable for the notification request/exibition. 

- **Notification Icon Resource Id**: This parameter sets the small icon that will be shown on the notification bar. If no icon is set, it will show the default android logo.

    > - Default Value: Android's default launch icon logo

Usage
---

```java
NotificationAdRequest request = new NotificationAdRequest();

// The icon that will be shown on the notification alert
request.setNotificationIconResourceId(iconResourceId);

// If the sdk should ask for Location permission when enabling the notification ads. Required for Android M and above.
request.setAskForPermissionEnabled(boolean) 

InLocoMedia.setNotificationAdRequest(activity, request);
```

Recommendations
---
- The notification service has some optimizations that may delay the Ad delivery to reduce considerably the battery usage. If you want to make a quick test to receive the Ad at the exact moment, you can just call as shown below:
```java
InLocoMedia.setNotificationAdEnabled(Activity, true);
InLocoMedia.setNotificationAdEnabled(Activity, false);
```

It can be done with a toggle view that allows the user to opt-out the service. It's recommended to allow the user to disable it if he does not want to receive the campaigns.

- When the activation is toggled, the device will reload the current monitored areas. 
So if you want to create a new campaign and immediately go test it, you need to wait 15 minutes for the campaign to be activated on the web and toggle the activation as shown above, to immediately replace the monitored areas before going to the campaign targeted area. The users won't need to do that, but the campaign may not affect the users currently on the created area. 


[dev_mode]: https://github.com/In-Loco-Media/inlocomedia-android-sdk/wiki/Getting-Started#testing-integration
[getting_started]: https://github.com/In-Loco-Media/inlocomedia-android-sdk/wiki/Getting-Started
[notifications_enable_audio_and_vibration]: https://s3.amazonaws.com/mobile-api/Android/2.00/Documentation/notification_ad_enable_audio_and_vibration.png