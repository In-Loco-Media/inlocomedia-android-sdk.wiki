This page will help you with the changes that occurred from release 1.x to 2.x.
Just check bellow what has changed and do the change accordingly

Ubee
---

- Class **in.ubee.api.Ubee** was removed. Please use **com.inlocomedia.android.InLocoMedia** instead;
- Class **in.ubee.api.UbeeOptions** was removed. Please use **com.inlocomedia.android.InLocoMediaOptions** instead;
- Method **UbeeOptions.setAdsKey(String id, String secret)** replaced to **InLocoMediaOptions.setAdsKey(String id)**;

## Old
```java
UbeeOptions options = UbeeOptions.getInstance(this);
options.setDevelopmentDevices();
options.setLogEnabled(true);
options.setAdsKey("app id", "secret");
Ubee.init(this, options);
```

## New
```java
InLocoMediaOptions options = InLocoMediaOptions.getInstance(this);
options.setDevelopmentDevices();
options.setLogEnabled(true);
options.setAdsKey("app id");
InLocoMedia.init(this, options);
```

Ads
---

- Class **in.ubee.api.ads.AdError** was removed. Please use **com.inlocomedia.android.ads.AdError** instead;
- Class **in.ubee.api.ads.AdType** was removed. Please use **com.inlocomedia.android.ads.AdType** instead;

### Display Ads

- Class **in.ubee.android.view.AdvertisementView** and **in.ubee.api.ads.AdView** were removed. Please use **com.inlocomedia.android.ads.AdView** instead;
- Method **AdView.onResume()** replaced to **AdView.resume()**;
- Method **AdView.onPause()** replaced to **AdView.pause()**;
- Method **AdView.onDestroy()** replaced to **AdView.destroy()**;

### InterstitialAd
- Class **in.ubee.api.ads.interstitial.InterstitialAd** was removed. Please use **com.inlocomedia.android.ads.interstitial.InterstitialAd** instead.
- Class **in.ubee.api.ads.interstitial.InterstitialAdListener** was removed. Please use **com.inlocomedia.android.ads.interstitial.InterstitialAdListener** instead.

### NativeAds 

- Class **in.ubee.api.ads.nativeads.NativeAdManager** was removed. Please use **com.inlocomedia.android.ads.nativeads.NativeAdManager** instead;
- Class **in.ubee.api.ads.nativeads.NativeAdManager$RequestListener** was removed. Please use **com.inlocomedia.android.ads.nativeads.NativeAdManager$RequestListener** instead;
- Class **in.ubee.api.ads.nativeads.NativeAdResponse** was removed. Please use **com.inlocomedia.android.ads.nativeads.NativeAdResponse** instead;

### NotificationAds
- Method **Ubee.setNotificationAdsEnabled(Context context)** replaced to **InLocoMedia.setNotificationAdsEnabled(Activity activity)**;

### Additional:
- Class **in.ubee.api.ads.AdRequest** was removed. Please use **com.inlocomedia.android.AdRequest** instead;
- Method **AdRequest.saveAsDefaultRequest(Context)** was removed;
- Method **AdRequest.clearDefaultRequest(Context)** was removed;
- Method **AdRequest.defaultRequest(Context)** was removed;