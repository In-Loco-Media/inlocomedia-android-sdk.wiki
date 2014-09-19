A InterstitialAd is an advertisement that will fill the screen with its content. It will appear on top of the current content and it allows the user to close it.

> After the advertisement is clicked, an url will be opened. For more info about it, read the [Deeplink](Deeplink) page

### Quick usage:

```java
InterstitialAd interstitialAd = new InterstitialAd(InterstitialAdActivity.this);
interstitialAd.setInterstitialAdListener(new InterstitialAdListener() {

    @Override
    public void onAdReady(final InterstitialAd ad) {
        //Called when the view has received an advertisement and is ready to be shown
        //You can call the interstitialAd present metodo here, or save it for any other moment you wish to present it.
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
interstitialAd.loadAd();
```


Aditional Configuration Parameters
---

- **Timeout**: You can set a timeout in seconds to request the ad. (Maximum time to check if there is any ad available)
    > Default Value: 15 seconds

## Usage:

```java 
AdvertisementView advertisementView = [...];

//Timeout 
advertisementView.setTimeout(AdvertisementView.TIMEOUT_DEFAULT);

[...]
```
