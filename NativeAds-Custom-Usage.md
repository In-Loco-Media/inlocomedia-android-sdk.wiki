Native ads are advertisements that allow you to customize them according to the look and feel of your application.

> These ads are intended for publishers who wish control their ads exhibition. If you use this method, you will be responsible to call the impression and click methods correctly

In general, native ads have the following elements:
- Title: The title for the ad
- Description: The main message for the ad
- Highlight text: An aditional complement text with a smaller size
- Icon: image of app icon (48x48 pixels)
- Feature image: The ad main image (400x209 pixels)
- Call to Action: The text that will leads the user to what will happen after the click.


Quickstart
===

- Create your AdUnit [here][new_ad_unit]

> If you are having trouble with the AdUnit, check [this][ad_unit] section

- Create an AdRequest and set your AdUnit and other parameters that you might want to specify:

```java 
AdRequest adRequest = new AdRequest();
adRequest.setAdUnitId(<Your Ad Unit>);
```

- Create a RequestListener to receive the callbacks for the request:
```java
NativeAdManager.RequestListener listener = new NativeAdManager.RequestListener() {

            @Override
            public void onAdReceived(final NativeAdResponse response) {
                // Ad has been received successfully
                // Do operations using CustomAdResponse
            }

            @Override
            public void onAdError(final AdError adError) {
                // an error occurred
            }
};
```

- Request an ad using CustomAdManager:
```java
// context has the current Context
NativeAdManager.requestAd(context, adRequest, listener);
```

NativeAdResponse
===

This class gives you access to the NativeAd attributes and also perform the necessary events.
```java
NativeAdManager.RequestListener listener = new NativeAdManager.RequestListener() {

            @Override
            public void onAdReceived(final NativeAdResponse response) {

                // The Ad's title
                String title = response.getTitle();

               // The Ad's description
                String description = response.getDescription();

               // The Ad's highlight text
                String highlightText = response.getHighlightText();
                
                // The Ad's Feature image url
                String mainImageUrl = response.getMainImageUrl();

                // The Ad's Feature icon url
                String mainImageUrl = response.getIconUrl();

                // The Ad's call to action text
                String callToCation = response.getCallToAction();

                ...
            }

            ...
};
```

Tracking Impression
===

To register the ad impression, just call the following method

```java
NativeAdResponse nativeAd = ...;
nativeAd.registerImpression(context);
```

Performing click
===

To execute the ad's action, just call the following method:

```java
NativeAdResponse nativeAd = ...;
nativeAd.performClick(context);
```

[new_ad_unit]: https://accounts.inlocomedia.compublishers/applications/ad_units/new
[ad_unit]: https://github.com/In-Loco-Media/inlocomedia-android-sdk/wiki/AdUnit