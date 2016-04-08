If you obfuscate your code with proguard, remember to put those lines in your proguard file:

```xml

# The library contains references to newer platform versions.
# Don't warn about those in case this app is linking against an older
# platform version. We know about them, and they are safe.

-keepattributes Signature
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