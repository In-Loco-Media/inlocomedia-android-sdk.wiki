Guide for updating from v1.1 to v1.2

###Download the new SDK [**here**](https://github.com/ubee/ubee-api-resources/archive/master.zip)

AdView listener
---
###Old:
```java            
adView.setAdListener(new AdViewListener() {

    @Override
    public void onAdViewReady(AdView adView) {}
            
    @Override
    public void onAdUnavailable(AdView adView) {

    }
});
```

###New:        
```java        
adView.setAdListener(new AdViewListener() {

    @Override
    public void onAdViewReady(AdView adView) {}
            
    @Override
    public void onAdError(AdView adView, AdError error) {
        adView.onDestroy(); //DO NOT FORGET to call this if you are going to switch to another AdNetork at this point.
    }
});
```

Added Google Play Service Dependency:
---
- [How to Install Google Play Services] [GPlayServices]

How to use the SDK with another AdNetwork
---
- [Recommended Flow] [Using Other Ad Networks] 
```java
advertisementView.setAdListener(new AdViewListener() {

    @Override
    public void onAdViewReady(AdView adView) {
        //The advertisement was completed and will be shown on the screen
    }

    @Override
    public void onAdError(final AdView adView, final AdError error) {
        if (error != AdError.NETWORK_NOT_AVAILABLE) {
            adView.onDestroy();
            parent.removeView(adView);

            //Load the advertisement from another AdNetwork
        }
    }
});
```
- **Warning**: Do not forget to [reduce the Request timeout][Reducing Request Timeout]

```java
AdvertisementView advertisementView = [...];
advertisementView.setTimeout(AdvertisementView.TIMEOUT_MIN);
```


[SDK]: https://github.com/ubee/ubee-api-resources/archive/master.zip
[Reducing Request Timeout]: https://github.com/ubee/ubee-android-sdk/wiki/Display-Ads#aditional-configuration-parameters
[Using Other Ad Networks]: https://github.com/ubee/ubee-android-sdk/wiki/Display-Ads#using-another-ad-network
[GPlayServices]: http://developer.android.com/google/play-services/setup.html