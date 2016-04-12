A Display ad is a view that shows an image-only Advertisement.
Currently, there are 4 types of Display Ads, each one with different dimensions.
When the advertisement is clicked, it will open the URL that was set on the advertisement url at it's creation.

> After the advertisement is clicked, an url will be opened. For more info about it, read the [Deeplink](Deeplink) page

Types
---
- Small Banner (320 x 50)
- Small Banner Landscape (480 x 32)
- Large Banner (320 x 100)
- Full Banner IAB (468 x 60)
- Banner Tablet (728 x 90)
- Fullscreen (320 x 480)
- Fullscreen Landscape (480 x 320)
- Fullscreen Tablet (768 x 1024)
- Fullscreen Tablet Landscape (1024 x 768)
- Tile (240 x 240)
- Medium Rectangle (300 x 250)
- Smart Banner

SmartBanner
---
Smart banners will show a full-width banner on any device.

It will choose the best ad type among Small Banner, Small Banner Landscape, Full Banner IAB and Banner Tablet according to the screen size and orientation.

When an image ad won't take up the entire allotted space for the banner, we'll center the image and use a textile filler (see image) to fill up the remaining space. 

![smart_banner_example]

Quickstart
---

- Create your AdUnit [here][new_ad_unit]

> If you are having trouble with the AdUnit, check [this][ad_unit] section

- Create your AdView to show your AdUnit

```java 
AdView adView = new AdView(context);
adView.setType(AdType.DISPLAY_BANNER_SMALL);
AdRequest adRequest = new AdRequest();
adRequest.setAdUnitId(getString(R.string.display_ad_unit));
adView.loadAd(adRequest);

// The parent view where you want to attach the AdView
parent.addView(adView);
```

### Using XML

You just need to add a **AdView** in your xml layout and select the **type**.
```xml
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent" >

    <!-- Your layout -->

    <com.inlocomedia.android.ads.AdView
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        app:ubLoadOnAttach="true"
        app:ubAdType="display_banner_small" />
</FrameLayout>
```

>**Attention!** You need to define the *xmlns:app="http://schemas.android.com/apk/res-auto"* namespace to access the *app:type* attribute. 

## Notify Activity Lifecycle Events
You need notify the Activity lifecycle events for *AdView* internal control.
```java
@Override
public void onResume() {
    super.onResume();
    if (adView != null) {
       adView.resume();
    }
} 

@Override
public void onPause() {
    if (adView != null) {
    // The pause method receives a boolean that you should fill with the activity isFinishing() method, or false if you do no have the access to the method
       adView.pause(isFinishing());
    }
    super.onPause();
}

@Override
public void onDestroy() {
    if (adView != null) {
       adView.destroy();
    }
    super.onDestroy();
}
```

AdView load Listener
===
If you wish to receive the callback operations, add an **AdViewListener** to your *AdView*:
```java 
adView.setAdListener(new AdViewListener() {
 
    @Override
    public void onAdViewReady(AdView adView) {
        //The advertisement was completed and will be shown on the screen
    }
    
    @Override
    public void onAdError(final AdView adView, final AdError error) {
        //Error on ad request
    }
});
```
> **Attention!** You must set the *AdViewListener* before the *AdView* is loaded. 
> If you load the view from the xml, you must not enable the **loadOnAtatch** option to ensure that the *AdView* won't load before the *setAdListener()* is called.

Aditional Configuration Parameters
---

- **LoadOnAttach**: Enable the *AdView* to load a new advertisement automatically when it's attached to the window.
    > Default Value: false

## Usage:

```java 
AdView adView = [...];

//Auto Refresh
adView.setAutoRefreshInterval(AdView.AUTO_REFRESH_INTERVAL_MIN); //30 seconds

//Load on Attach
adView.setLoadOnAttach(true);
[...]
```

### Using XML
```xml
<com.inlocomedia.android.ads.AdView
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    app:ubAdType="display_full_screen"
    app:ubLoadOnAttach="true"
    />
```

> You can also disable the AutoRefresh feature. For that, just use the code bellow

> ```java 
> AdView adView = [...];
> adView.setAutoRefreshDisabled();
> [...]
> ```

> **Using XML**:

> ```xml
> <com.inlocomedia.android.ads.AdView
>     android:layout_width="wrap_content"
>     android:layout_height="wrap_content"
>     app:ubAdType="display_full_screen"
>     app:ubAutoRefreshInterval="disabled"/> 
> ```

[smart_banner_example]: https://s3.amazonaws.com/mobile-api/Android/v1.4/Documentation/smart_banner_example.png
[new_ad_unit]: https://accounts.inlocomedia.com/pt-BR/publishers/applications/ad_units/new
[ad_unit]: https://github.com/In-Loco-Media/inlocomedia-android-sdk/wiki/AdUnit