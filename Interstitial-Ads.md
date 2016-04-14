An InterstitialAd is an advertisement that will fill the screen with its contents. It will appear on top of the current content and it allows the user to close it.

> After the advertisement is clicked, an url will be opened. For more info about it, read the [Deeplink](Deeplink) page

### Quick usage:

- Create your AdUnit [here][new_ad_unit]
> If you are having trouble with the AdUnit, check [this][ad_unit] section

- Put the code bellow where you want to show the Ad to do this test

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

> **On this example we call the method ad.show() on the onAdReady which notify when the InterstitialAd is loaded**

[new_ad_unit]: https://accounts.inlocomedia.com/pt-BR/publishers/applications/ad_units/new
[ad_unit]: https://github.com/In-Loco-Media/inlocomedia-android-sdk/wiki/AdUnit