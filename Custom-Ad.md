Custom ads are advertisements that allow you to make your own style using custom fields. 

> These ads are intended for publishers who wish to submit their own campaigns and In Loco Media does not provide campaigns in this format.

In general, native ads have the following elements:
- Primary Image
- Secondary Image
- Custom fields

All custom options of a custom ad are contained in a JSONObject in its custom fields attribute.

Quickstart
---

- Create your AdUnit [here][new_ad_unit]

> If you are having trouble with the AdUnit, check [this][ad_unit] section

- Create an AdRequest and set your AdUnit and other parameters that you might want to specify:

```java 
AdRequest adRequest = new AdRequest();
adRequest.setAdUnitId(<Your Ad Unit>);
```

- Create a RequestListener to receive the callbacks for the request:
```java
CustomAdManager.RequestListener listener = new CustomAdManager.RequestListener() {

            @Override
            public void onAdReceived(final CustomAdResponse response) {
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
CustomAdManager.requestAd(context, adRequest, listener);
```

CustomAdResponse
---

This class gives you access to the CustomAd attributes. It is possible to get the JSONObject or any of its fields using the keys.
```java
CustomAdManager.RequestListener listener = new CustomAdManager.RequestListener() {

            @Override
            public void onAdReceived(final CustomAdResponse response) {
                // Returns the primary image url
                String primaryUrl = response.getPrimaryImageUrl();
                
                // Returns the secondary image url
                String secondaryUrl = response.getSecondaryImageUrl();

                // Returns the JSONObject containing custom fields
                JSONObject json = response.getCustomFields();
                
                // Returns the integer value of the field with key "key1" or -1 if this field does not exist
                int value = response.getIntField("key1", -1);

                ...
            }

            ...
};
```

With the CustomAdResponse, you can use the advertisement attributes to show it as you see fit.


Tracking Impression
===

To register the ad impression, just call the following method

```java
CustomAdResponse customAd = ...;
customAd.registerImpression(context);
```

Performing click
===

To execute the ad's action, just call the following method:

```java
CustomAdResponse customAd = ...;
customAd.performClick(context);
```


[new_ad_unit]: https://accounts.inlocomedia.com/publishers/applications/ad_units/new
[ad_unit]: https://github.com/In-Loco-Media/inlocomedia-android-sdk/wiki/AdUnit