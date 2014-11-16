A Display ad is a view that shows an image only Advertisement.
Currently, there are 4 types of Display Ads, each one with a different dimensions to your choice.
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
- Smart Banner

SmartBanner
---
Smart banners will show a full-width banner on any device.

It will choose the best ad type among Small Banner, Small Banner Landscape, Full Banner IAB and Banner Tablet according to the screen size and orientation.

When an image ad won't take up the entire allotted space for the banner, we'll center the image and use a textile filler (see image) to fill up the remaining space. 

![smart_banner_example]

Quickstart
---

```java 
AdvertisementView advertisementView = new AdvertisementView(context);
advertisementView.setType(AdType.DISPLAY_BANNER_SMALL);
parent.addView(advertisementView);
advertisementView.loadAd();
```

### Using XML

You just need to add a **AdvertisementView** in your xml layout and select the **type**.
The view will stay hidden (View.GONE) until the ad is loaded.
```xml
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent" >

    <!-- Your layout -->

    <in.ubee.android.view.AdvertisementView
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        app:ubLoadOnAttach="true"
        app:ubAdType="display_full_screen" />
</FrameLayout>
```

>**Attention!** You need to define the *xmlns:app="http://schemas.android.com/apk/res-auto"* namespace to access the *app:type* attribute. 

## Notify Activity Lifecycle Events
You need notify the Activity lifecycle events for *AdvertisementView* internal control.
```java
@Override
public void onResume() {
    super.onResume();
    if (advertisementView != null) {
      advertisementView.onResume();
    }
} 

@Override
public void onPause() {
    if (advertisementView != null) {
      advertisementView.onPause();
    }
    super.onPause();
}

@Override
public void onDestroy() {
    if (advertisementView != null) {
      advertisementView.onDestroy();
    }
    super.onDestroy();
}
```


AdvertisementView load Listener
===
If you wish to receive the callback operations, add an **AdViewListener** to your *AdvertisementView*:
```java 
advertisementView.setAdListener(new AdViewListener() {
 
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
> **Attention!** You must set the *AdViewListener* before the *AdvertisementView* is loaded. 
> If you load the view from the xml, you must not enable the **loadOnAtatch** option to ensure that the *AdvertisementView* won't load before the *setAdListener()* is called.

Aditional Configuration Parameters
---


- **AutoRefresh**: The *AdvertisementView* has an auto-refresh functionality. You can set a time interval in seconds to make the view automatically load new advertisements. It must be a value between 30 and 120 seconds.
    > Default Value: 30 seconds refresh time.

- **Timeout**: You can set a timeout in seconds to advertisement requests.
    > Default Value: 20 seconds

- **LoadOnAttach**: Enable the *AdvertisementView* to load a new advertisement automatically when it's attached to the window.
    > Default Value: false

## Usage:

```java 
AdvertisementView advertisementView = [...];

//Auto Refresh
advertisementView.setAutoRefreshInterval(AdvertisementView.AUTO_REFRESH_INTERVAL_MIN); //30 seconds

//Timeout 
advertisementView.setTimeout(AdvertisementView.TIMEOUT_DEFAULT);

//Load on Attach
advertisementView.setLoadOnAttach(true);
[...]
```

### Using XML
```xml
<in.ubee.android.view.AdvertisementView
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    app:ubAdType="display_full_screen"
    
    app:ubAutoRefreshInterval="min_interval"
    
    app:ubTimeout="default_timeout"
    
    app:ubLoadOnAttach="true"
    />
```

> You can also disable the AutoRefresh feature. For that, just use the code bellow

> ```java 
> AdvertisementView advertisementView = [...];
> advertisementView.setAutoRefreshDisabled();
> [...]
> ```

> **Using XML**:

> ```xml
> <in.ubee.android.view.AdvertisementView
>     android:layout_width="wrap_content"
>     android:layout_height="wrap_content"
>     app:ubAdType="display_full_screen"
>     app:ubAutoRefreshInterval="disabled"/> 
> ```

## How to use the SDK with another AdNetwork

If you intend to use another ad network when Ubee cannot fill the requested target (or in another error to your choice), you must notify the *AdvertisementView* to destroy and remove it from the window.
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
> If you are going to use another AdNetwork, you should reduce the timeout to avoid situations where the connection is bad and there is no advertisement to fill.
```java
AdvertisementView advertisementView = [...];
advertisementView.setTimeout(AdvertisementView.TIMEOUT_MIN);
```

[smart_banner_example]: https://s3.amazonaws.com/mobile-api/Android/v1.4/Documentation/smart_banner_example.png