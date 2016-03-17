## InLocoMedia SDK
Delivers context based advertisement according with the user current position and profile.

For more information, check our [website][In Loco Media].

#### Minimum supported version 9
> On versions lower than SDK 14, any AdRequest will return a regular request failure.

> Versions lower than 9 aren't supported. 

### InLocoMedia SDK v1

If you use version 1.x.x of the InLocoMedia SDK, follow the steps [**here**](Home-v1)

## Ad Mediation Platforms
Do you use one of these platforms?

|           AdMob           |            DFP          |            MoPub          |
|---------------------------|-------------------------|---------------------------|
|[![AdMob]](AdMob-Mediation-v1)| [![DFP]](DFP-Mediation-v1) |[![MoPub]](MoPub-Mediation-v1)|

## Getting Started
* **[[Getting Started|Getting-Started-v1]]**

### Available advertisements types:
* **[[Display Ads|Display-Ads-v1]]**: Image only advertisement in different sizes;
* **[[Interstitial Ads|Interstitial-Ads-v1]]**: Advertisement that fills the screen, appearing on top of the current content and allows the user to close it
* **[[Native Ads|Native-Ads-v1]]**: Custom advertisements, with multiple content that can be customized to the look and feel of your app;
* **[[Notification Ads|Notification-Ads-v1]]**: Notification ad that will be triggered when the user enter the targeted area.

### Targeting
In this section you will learn how to manipulate the target we will use to choose the advertisement.

Currently configurable features:
- **[[User Profile|Targeting-v1#user-profile]]**

## Analytics
- [**InLocoMedia Analytics**] (Analytics-v1)

## Sample Projects:
- This repository contains the sample projects. Currently only available for Android Studio.
- To use it:
   - Download this repository
   - Open the Android Studio.
   - Select: **Open an existing Android Studio Project**
   - Browse to the downloaded file folder **inlocomedia-android-sdk/**
   - Select the **build.gradle** file
   - A popup should be shown. Press **OK** to proceed.
   - You should have a Android Studio workspace with two sample projects. 

[In Loco Media]: http://inlocomedia.com
[AdMob]: https://s3.amazonaws.com/mobile-api/Android/v1.6/Documentation/admob_logo.png
[MoPub]: https://s3.amazonaws.com/mobile-api/Android/v1.6/Documentation/mopub_logo.png
[DFP]: https://s3.amazonaws.com/mobile-api/Android/v1.6/Documentation/dfp_logo.jpg