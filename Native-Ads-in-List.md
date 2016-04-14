To use Native ads in your list you need to create a **NativeAdListAdapter** or **NativeAdRecyclerAdapter** and use them in your ListView/RecyclerView.

Quickstart
---

- Create your AdUnit [here][new_ad_unit]

> If you are having trouble with the AdUnit, check [this][ad_unit] section

- Create your AdView to show your AdUnit
###In ListView
```java
List<String> values = ...;

ArrayAdapter<String> originalAdapter = new ArrayAdapter<>(this, android.R.layout.simple_list_item_1, values);

// Include your Ad Layout here. You can use the one bellow as an example
NativeAdListAdapter adAdapter = new NativeAdListAdapter(this, originalAdapter, R.layout.ub_native_large);

AdRequest adRequest = new AdRequest().setAdUnitId(<YOUR_AD_UNIT_ID>);
adAdapter.loadAds(adRequest);

ListView listView = (ListView) findViewById(android.R.id.list);
listView.setAdapter(adAdapter);
```

###In RecyclerView
```java
List<String> values = ...;

ArrayAdapter<String> originalAdapter = new ArrayAdapter<>(this, android.R.layout.simple_list_item_1, values);

// Include your Ad Layout here. You can use the one bellow as an example
NativeAdRecyclerAdapter adAdapter = new NativeAdRecyclerAdapter(this, originalAdapter, R.layout.ub_native_large);

AdRequest adRequest = new AdRequest().setAdUnitId(<YOUR_AD_UNIT_ID>);
adAdapter.loadAds(adRequest);

RecyclerView recyclerView = (RecyclerView) findViewById(android.R.id.list);
recyclerView.setLayoutManager(/* You can use the LayoutManager of your preference */);
recyclerView.setAdapter(adAdapter);
```

Notify Activity Lifecycle Events
---
You need notify the Activity destroy event to *NativeAdAdapter* for internal control.
```java
@Override
public void onDestroy() {
    if (adAdapter != null) {
       adAdapter.destroy();
    }
    super.onDestroy();
}
```

Styling
---
The main advantage of Native ads is that you can stylize the advertisement as you want.

To do this, you have to use an **AdAdapterItemView** in your native ad layout xml, where you will set the style resource, and after pass the layout and the AdAdapterItemView id to the constructor of the NativeAdAdapter.

```xml
<!-- stylized_native_ad.xml -->

<?xml version="1.0" encoding="utf-8"?>
<com.inlocomedia.android.ads.nativeads.AdAdapterItemView
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/ad_item"
    style="@style/UBNativeAd"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:clickable="true">

    <!--Include your Ad Layout here.-->
    <include layout="@layout/ub_native_large"/>

</com.inlocomedia.android.ads.nativeads.AdAdapterItemView>
```

```java
NativeAdListAdapter adAdapter = new NativeAdListAdapter(this, adapter, R.layout.stylized_native_ad, R.id.ad_item);
```

```java
NativeAdRecyclerAdapter adAdapter = new NativeAdRecyclerAdapter(this, adapter, R.layout.stylized_native_ad, R.id.ad_item);
```

Bellow you see all attributes that you can stylize, which already exist on the Library Project. 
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
- **Display mode**: Set the display mode of a NativeAdAdapter. The possible values are *IMMEDIATELY* and *AFTER_SCROLLING*.
    - *IMMEDIATELY*: When an ad is loaded, it is put in a current visible position of the list.
    - *AFTER_SCROLLING*: When the ad is loaded, it is put out of the current portion visible of the list, so the ad will appear only after the user scrolling. 
        
        > The mode *AFTER_SCROLLING* don't cause that unpleasant abrupt changes in the list when the ads are loaded. 
 
    > Default Value: IMMEDIATELY

- **Interval between ads**: Set the amount of original items that will be showed between each native ad.

    > Default Value: 5

- **Ad initial position**: Set the position of the first native ad.

    > Default Value: 'The same value as the interval between items'

- **Ad limits**: Set the limit of native ads loaded in that adapter.

    > Default Value: 'No Limit'

<br>
 
The Native Ad List parameters can be set in Ad Unit page, in In Loco Media dashboard.
![native_ad_config_list]

[native_ad_config_list]: https://s3.amazonaws.com/mobile-api/Android/2.00/Documentation/native_ad_unit_config_list.png

[new_ad_unit]: https://accounts.inlocomedia.com/publishers/applications/ad_units/new
[ad_unit]: https://github.com/In-Loco-Media/inlocomedia-android-sdk/wiki/AdUnit