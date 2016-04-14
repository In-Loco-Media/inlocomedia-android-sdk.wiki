An InterstitialAd is an advertisement that will fill the screen with its contents. It will appear on top of the current content and it allows the user to close it.

> After the advertisement is clicked, an url will be opened. For more info about it, read the [Deeplink](Deeplink) page

Quick Start:
===

- Create your AdUnit [here][new_ad_unit]
> If you are having trouble with the AdUnit, check [this][ad_unit] section

- Create your InterstitialAd

```java 
InterstitialAd interstitialAd = new InterstitialAd(context);
AdRequest adRequest = new AdRequest();
adRequest.setAdUnitId("<Your Ad Unit created on the link above>");
interstitialAd.loadAd(adRequest);
```

- Call the **InterstitialAd.show()** method at the moment when you want to present it:
```java
if (interstitialAd.isLoaded()) {
   interstitialAd.show();
}
```
> Do not forget to verify if the InterstitialAd is loaded before trying to present the it, as shown above

InterstitialAd Events:
===

You can listen to the InterstitialAd events to perform any additional action.  

```java
InterstitialAd interstitialAd = new InterstitialAd(context);
interstitialAd.setInterstitialAdListener(new InterstitialAdListener() {

    @Override
    public void onAdReady(final InterstitialAd ad) {
        //Called when the view has received an advertisement and is ready to be shown
        //You can call the interstitialAd present method here, or save it for any other moment you wish to present it.
    }
    
    @Override
    public void onAdError(InterstitialAd ad, AdError error) {
        //Called when the ad request has failed.
    }

    @Override
    public void onAdOpened(InterstitialAd ad) {
        //Called right before the interstitialAd content is presented on the screen 
    }

    @Override
    public void onAdClosed(InterstitialAd ad) {
        //Called right before the interstitialAd content is dismissed on the screen 
    }
});
```

Example
---
The example below will present the InterstitialAd as soon as it is loaded. 

It will call the **InterstitialAd.show()** method when the **InterstitialAdListener.onAdReady(InterstitialAd ad)** callback is executed. 

```java
InterstitialAd interstitialAd = new InterstitialAd(context);
interstitialAd.setInterstitialAdListener(new InterstitialAdListener() {

    @Override
    public void onAdReady(final InterstitialAd ad) {
        //Called when the view has received an advertisement and is ready to be shown
        //You can call the interstitialAd present method here, or save it for any other moment you wish to present it.
        ad.show();
    }
    
    @Override
    public void onAdError(InterstitialAd ad, AdError error) {
        //Called when the ad request has failed.
    }

    @Override
    public void onAdOpened(InterstitialAd ad) {
        //Called right before the interstitialAd content is presented on the screen 
    }

    @Override
    public void onAdClosed(InterstitialAd ad) {
        //Called right before the interstitialAd content is dismissed on the screen 
    }
});

AdRequest adRequest = new AdRequest();
adRequest.setAdUnitId("<Your Ad Unit created on the link above>");
interstitialAd.loadAd(adRequest);
```

[new_ad_unit]: https://accounts.inlocomedia.com/pt-BR/publishers/applications/ad_units/new
[ad_unit]: https://github.com/In-Loco-Media/inlocomedia-android-sdk/wiki/AdUnit