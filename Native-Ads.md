Native ads are advertisements that allow you to customize it according the look and feel of your application.
> After the advertisement is clicked, an url will be opened. For more info about it, read the [Deeplink](Deeplink) page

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

There are 3 predefined types of Native Ad: Small, Large and Coupon. Each type disposes the elements in a different way.

Types
---
### Small
![native_small_guideline]
### Large
![native_large_guideline]
### Coupon
![native_coupon_guideline]


> If you want to rearrange the elements of a native ad to to fit better in your layout, you can edit the layout xml files in the *ubee-api-resources* project. But you can **only arrange** the elements. If you remove any element of the layout, the advertisement will not load!

Quickstart
---
To use Native ads you just need to create an **AdvertisementView** xml file, select the **type**, and set it's style.
```xml
<?xml version="1.0" encoding="utf-8"?>
<in.ubee.android.view.AdvertisementView xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res/in.ubee.ads.example"
    style="@style/UBNativeAd"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    app:ubAdType="native_small" />
```

>**Attention!** You need define the *xmlns:app="http://schemas.android.com/apk/res-auto"* namespace to access the *app:ubAdType* attribute.

```java 
LayoutInflater inflater = LayoutInflater.from(context);
AdvertisementView advertisementView = (AdvertisementView) inflater.inflate(R.layout.native_small_list, null);
advertisementView.loadAd();
parent.addView(advertisementView);
```

### Using XML

To use Native ads you just need to add an **AdvertisementView** in your xml layout and select the **type**.
```xml
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent" >

     <!-- Your Layout -->

    <in.ubee.android.view.AdvertisementView
        style="@style/UBNativeAd"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        app:ubLoadOnAttach="true"
        app:ubAdType="native_small" />
</FrameLayout>
```

Notify Activity Lifecycle Events
---
You need notify the Activity lifecycle events to *AdvertisementView* for internal control.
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
---
If you wish to receive the callback operations, add an **AdViewListener** to your *AdvertisementView*:
```java 
advertisementView.setAdListener(new AdViewListener() {
 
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
> **Attention!** You must set the *AdViewListener* before the *AdvertisementView* is loaded. 
> If you load the view from the xml, you must not enable the **loadOnAtatch** option to ensure that the *AdvertisementView* won't load before the *setAdListener()* is called.

Styling
---
The main advantage of Native ads is that you can stylize the advertisement as you want.

To do this, you have to create a style resource to set the *AdvertisementView* attributes. In the following example, you see all attributes that you can stylize, which already exists on the Library Project. 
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


Aditional Configuration Parameters
---

- **AutoRefresh**: The *AdvertisementView* has an auto-refresh functionality. You can set a time interval in seconds to make the view automatically load new advertisements. It must be a value between 30 and 120 seconds.
    > Default Value: 30 seconds refresh time.

- **Timeout**: You can set a timeout in seconds to advertisement requests.
    > Default Value: 20 seconds

- **LoadOnAttach**: Enable the *AdvertismentView* to load a new advertisement automatically when it's attached to the window.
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
    style="@style/UBNativeAd"
    app:ubAdType="native_small"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    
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
>     style="@style/UBNativeAd"
>     app:ubAdType="native_small"
>     android:layout_width="wrap_content"
>     android:layout_height="wrap_content"
>     app:ubAdType="display_full_screen"
>     app:ubAutoRefreshInterval="disabled"/> 
> ```


<in.ubee.android.view.AdvertisementView
    style="@style/UBNativeAd"
    app:ubAdType="native_small"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    app:ubAdType="native_small"
    app:ubTimeout="default_timeout"/> 

[native_small_guideline]: https://s3.amazonaws.com/mobile-api/Android/v1.2/Documentation/native_ad_small_guideline.png
[native_large_guideline]: https://s3.amazonaws.com/mobile-api/Android/v1.2/Documentation/native_ad_large_guideline.png
[native_coupon_guideline]: https://s3.amazonaws.com/mobile-api/Android/v1.2/Documentation/native_ad_coupon_guideline.png