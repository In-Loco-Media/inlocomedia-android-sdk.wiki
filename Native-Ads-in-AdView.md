To use Native ads in an AdView you just need to create an **AdView** xml file, select the **type**, and set its **style**.

Quickstart
---

- Create your AdUnit [here][new_ad_unit]

> If you are having trouble with the AdUnit, check [this][ad_unit] section


This example was named 'native_large_list':
```xml
<?xml version="1.0" encoding="utf-8"?>
<com.inlocomedia.android.ads.AdView 
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    style="@style/Widget.InLocoMedia.NativeAd"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    app:ilmAdType="native_large" >

    <!--Include your Ad Layout here. You can use the one below as an example-->

    <include layout="@layout/ilm_native_large"/>

</com.inlocomedia.android.ads.AdView>
```

>**Attention!** You need define the *xmlns:app="http://schemas.android.com/apk/res-auto"* namespace to access the *app:ilmAdType* attribute.

```java 
LayoutInflater inflater = LayoutInflater.from(context);
AdView adView = (AdView) inflater.inflate(R.layout.native_large_list, null);
adView.loadAd();

// The parent where you want to attach your AdView
parent.addView(adView);
```

### Using in XML Layout

To use Native ads you just need to add an **AdView** in your xml layout and select the **type**.
```xml
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent" >

     <!-- Your Layout -->

    <om.inlocomedia.android.ads.AdView
        style="@style/Widget.InLocoMedia.NativeAd"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        app:ilmLoadOnAttach="true"
        app:ilmAdType="native_large">

        <!--Include your Ad Layout here. You can use the one bellow as an example-->
        <include layout="@layout/ilm_native_large"/>

    </om.inlocomedia.android.ads.AdView>
</FrameLayout>
```

Notify Activity Lifecycle Events
---
You need notify the Activity lifecycle events to *AdView* for internal control.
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
---
If you wish to receive the callback operations, add an **AdViewListener** to your *AdView*:
```java 
adView.setAdListener(new AdViewListener() {
 
    @Override
    public void onAdViewReady(AdView adView) {
        //The advertisement was completed and will be shown on the screen
    }
    
    @Override
    public void onAdError(final AdView adView, final AdError error);
        //Error on ad request
    }
});
```
> **Attention!** You must set the *AdViewListener* before the *AdView* is loaded. 
> If you load the view from the xml, you must not enable the **loadOnAtatch** option to ensure that the *AdView* won't load before the *setAdListener()* is called.

Styling
---
The main advantage of Native ads is that you can stylize the advertisement as you want.

To do this, you have to create a style resource to set the *AdView* attributes. In the following example, you see all attributes that you can stylize, which already exist on the Library Project. 
```xml
<style name="Widget.InLocoMedia.NativeAd" parent="@android:style/Widget">
    <item name="ilmTitleTextStyle">@style/Widget.InLocoMedia.NativeAd.Title</item>
    <item name="ilmDescriptionTextStyle">@style/Widget.InLocoMedia.NativeAd.Description</item>
    <item name="ilmHighlightTextStyle">@style/Widget.InLocoMedia.NativeAd.Highlight</item>
    <item name="ilmButtonTextStyle">@style/Widget.InLocoMedia.NativeAd.ButtonText</item>
    <item name="ilmOfferTextStyle">@style/Widget.InLocoMedia.NativeAd.Offer</item>
    <item name="ilmExpirationTextStyle">@style/Widget.InLocoMedia.NativeAd.Expiration</item>
    <item name="ilmBackgroundButton">@drawable/ilm_background_button</item>
</style>

<style name="Widget.InLocoMedia.NativeAd.Title" parent="@android:style/Widget.TextView">
    <item name="android:textSize">17sp</item>
    <item name="android:textStyle">bold</item>
</style>

<style name="Widget.InLocoMedia.NativeAd.Highlight" parent="@android:style/Widget.TextView">
    <item name="android:textSize">14sp</item>
    <item name="android:textColor">@color/ilm_green_highlight</item>
</style>

<style name="Widget.InLocoMedia.NativeAd.Description" parent="@android:style/Widget.TextView">
    <item name="android:textColor">@color/ilm_gray_dark</item>
    <item name="android:textSize">14sp</item>
</style>

<style name="Widget.InLocoMedia.NativeAd.ButtonText" parent="@android:style/Widget.TextView">
    <item name="android:textColor">@color/ilm_native_button</item>
    <item name="android:textSize">14sp</item>
    <item name="android:textStyle">bold</item>
</style>

<style name="Widget.InLocoMedia.NativeAd.Expiration" parent="@android:style/Widget.TextView">
    <item name="android:singleLine">true</item>
    <item name="android:textColor">@color/ilm_gray_dark</item>
    <item name="android:textSize">13sp</item>
</style>

<style name="Widget.InLocoMedia.NativeAd.Offer" parent="@android:style/Widget.TextView">
    <item name="android:textColor">@color/ilm_green_highlight</item>
    <item name="android:textSize">14sp</item>
    <item name="android:textStyle">bold</item>
</style>
```


Additional Configuration Parameters
---

- **LoadOnAttach**: Enable the *AdView* to load a new advertisement automatically when it's attached to the window.
    
    > Default Value: false

    #### Usage:
    ```java 
    AdView adView = [...];

    //Load on Attach
    adView.setLoadOnAttach(true);
    [...]
    ```

    ##### Using XML
    ```xml
    <com.inlocomedia.android.ads.AdView
        style="@style/Widget.InLocoMedia.NativeAd"
        app:ilmAdType="native_small"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"    
        app:ilmLoadOnAttach="true">
    </com.inlocomedia.android.ads.AdView>
    ```
<br>

- **Refresh rate**: Enable the *AdView* to load a new advertisement automatically when it's attached to the window.
    > Default Value: 30 seconds

    #### Usage:
    You can set the Refresh rate in the Ad Unit page, in the In Loco Media dashboard.

![native_ad_config]

[native_ad_config]: https://s3.amazonaws.com/mobile-api/Android/v2/Documentation/native_ad_unit_config.png
[new_ad_unit]: https://accounts.inlocomedia.com/publishers/applications/ad_units/new
[ad_unit]: https://github.com/In-Loco-Media/inlocomedia-android-sdk/wiki/AdUnit