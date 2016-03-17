Native ads are advertisements that allow you to customize them according to the look and feel of your application.

> After the advertisement is clicked, an url will be opened. For more info about it, read the [Deeplink](Deeplink-v1) page

In general, native ads have the follow elements:
- Title
- Description
- Highlight text
- Icon
- Feature image
- Button
- Price
- OriginalPrice
- Percentage

There are 2 predefined types of Native Ad: Small, Large. Each type disposes the elements in a different way.

Types
---
### Small
![native_small_guideline]
### Large
![native_large_guideline]

> If you want to rearrange the elements of a native ad to to fit better your layout, you can create your own layout. But you can **only arrange** the elements. If you remove any element of the layout, the advertisement may not load!

Quickstart
---
To use Native ads you just need to create an **AdView** xml file, select the **type**, and set its style.
This example was named 'native_large_list'
```xml
<?xml version="1.0" encoding="utf-8"?>
<in.ubee.api.ads.AdView xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    style="@style/UBNativeAd"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    app:ubAdType="native_large" >

    <!--Include your Ad Layout here. You can use the one bellow as an example-->

    <include layout="@layout/ub_native_large"/>

</in.ubee.api.ads.AdView>
```

>**Attention!** You need define the *xmlns:app="http://schemas.android.com/apk/res-auto"* namespace to access the *app:ubAdType* attribute.

```java 
LayoutInflater inflater = LayoutInflater.from(context);
AdView adView = (AdView) inflater.inflate(R.layout.native_large_list, null);
adView.loadAd();
parent.addView(adView);
```

### Using XML

To use Native ads you just need to add an **AdView** in your xml layout and select the **type**.
```xml
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent" >

     <!-- Your Layout -->

    <in.ubee.api.ads.AdView 
        style="@style/UBNativeAd"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        app:ubLoadOnAttach="true"
        app:ubAdType="native_large">

        <!--Include your Ad Layout here. You can use the one bellow as an example-->
        <include layout="@layout/ub_native_large"/>

    </in.ubee.api.ads.AdView>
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
       adView.onResume();
    }
} 

@Override
public void onPause() {
    if (adView != null) {
       adView.onPause();
    }
    super.onPause();
}

@Override
public void onDestroy() {
    if (adView != null) {
       adView.onDestroy();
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
<style name="UBNativeAd" parent="@android:style/Widget">
        <item name="android:background">@android:color/white</item>
        <item name="ubTitleTextStyle">@style/UBNativeAd.Title</item>
        <item name="ubDescriptionTextStyle">@style/UBNativeAd.Description</item>
        <item name="ubHighlightTextStyle">@style/UBNativeAd.Highlight</item>
        <item name="ubButtonTextStyle">@style/UBNativeAd.ButtonText</item>
        <item name="ubDiscountPercentageTextStyle">@style/UBNativeAd.DiscountPercentage</item>
        <item name="ubPromotionalPriceTextStyle">@style/UBNativeAd.PromotionalPrice</item>
        <item name="ubNonPromotionalPriceTextStyle">@style/UBNativeAd.NonPromotionalPrice</item>
        <item name="ubBackgroundButton">@drawable/bg_button</item>
    </style>

    <style name="UBNativeAd.Title" parent="@android:style/Widget.TextView">
        <item name="android:textSize">17sp</item>
        <item name="android:textStyle">bold</item>
        <item name="typeface">@null</item>
    </style>

    <style name="UBNativeAd.Highlight" parent="@android:style/Widget.TextView">
        <item name="android:textSize">14sp</item>
        <item name="android:textColor">@color/ub_green_highlight</item>
        <item name="typeface">@null</item>
    </style>

    <style name="UBNativeAd.Description" parent="@android:style/Widget.TextView">
        <item name="android:textColor">@color/ub_gray_dark</item>
        <item name="android:textSize">14sp</item>
        <item name="typeface">@null</item>
    </style>

    <style name="UBNativeAd.ButtonText" parent="@android:style/Widget.TextView">
        <item name="android:textColor">@color/ub_native_button</item>
        <item name="android:textSize">14sp</item>
        <item name="android:textStyle">bold</item>
        <item name="typeface">@null</item>
    </style>

    <style name="UBNativeAd.DiscountPercentage" parent="@android:style/Widget.TextView">
        <item name="android:background">@drawable/ub_discount_percentage</item>
        <item name="android:textStyle">bold</item>
        <item name="android:singleLine">true</item>
        <item name="android:textSize">16sp</item>
        <item name="android:textColor">#FFF</item>
    </style>

    <style name="UBNativeAd.NonPromotionalPrice" parent="@android:style/Widget.TextView">
        <item name="android:singleLine">true</item>
        <item name="android:textColor">@color/ub_gray_dark</item>
        <item name="android:textSize">13sp</item>
    </style>

    <style name="UBNativeAd.PromotionalPrice" parent="@android:style/Widget.TextView">
        <item name="android:singleLine">true</item>
        <item name="android:textColor">@color/ub_green_highlight</item>
        <item name="android:textSize">14sp</item>
        <item name="android:textStyle">bold</item>
    </style>
```


Additional Configuration Parameters
---

- **AutoRefresh**: The *AdView* has an auto-refresh functionality. You can set a time interval in seconds to make the view automatically load new advertisements. It must be a value between 30 and 120 seconds.
    > Default Value: 30 seconds refresh time.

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
<in.ubee.api.ads.AdView
    style="@style/UBNativeAd"
    app:ubAdType="native_small"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    
    app:ubAutoRefreshInterval="min_interval"
    
    app:ubLoadOnAttach="true">
</in.ubee.api.ads.AdView>
```

> You can also disable the AutoRefresh feature. For that, just use the code below

> ```java 
> AdView adView = [...];
> adView.setAutoRefreshDisabled();
> [...]
> ```

> **Using XML**:

> ```xml
> <in.ubee.api.ads.AdView
>     style="@style/UBNativeAd"
>     app:ubAdType="native_small"
>     android:layout_width="wrap_content"
>     android:layout_height="wrap_content"
>     app:ubAdType="display_full_screen"
>     app:ubAutoRefreshInterval="disabled"/> 
> ```


<in.ubee.api.ads.AdView
    style="@style/UBNativeAd"
    app:ubAdType="native_small"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    app:ubAdType="native_small"
    app:ubTimeout="default_timeout"/> 

[native_small_guideline]: https://s3.amazonaws.com/mobile-api/Android/v1.2/Documentation/native_ad_small_guideline.png
[native_large_guideline]: https://s3.amazonaws.com/mobile-api/Android/v1.2/Documentation/native_ad_large_guideline.png
[native_coupon_guideline]: https://s3.amazonaws.com/mobile-api/Android/v1.2/Documentation/native_ad_coupon_guideline.png