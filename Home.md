## InLocoMedia SDK
Delivers context based advertising according to the user's current position and profile.

For more information, check our [website][In Loco Media].

#### Minimum Android supported version: 9
> On versions lower than SDK 14, any AdRequest will return a regular request failure.

> Versions lower than 9 aren't supported. 

## Ad Mediation Platforms
Do you use one of these platforms?

|           AdMob           |            DFP          |            MoPub          |
|---------------------------|-------------------------|---------------------------|
|[![AdMob]](AdMob-Mediation)| [![DFP]](DFP-Mediation) |[![MoPub]](MoPub-Mediation)|

## Getting Started
* **[[Getting Started|Getting-Started]]**

### Available advertisements types:
* **[[Display Ads|Display-Ads]]**: Image-only advertisement in different sizes;
* **[[Interstitial Ads|Interstitial-Ads]]**: Advertisement that fills the screen, appearing on top of the current content and allowing the user to close it.
* **[[Native Ads|Native-Ads]]**: Custom advertisement, with multiple content that can be customized to the look and feel of your app;
* **[[Notification Ads|Notification-Ads]]**: Notification ad that will be triggered when the user enters the targeted area.

### Targeting
In this section you will learn how to manipulate the target that we will use to choose the advertisement.

Currently configurable features:
- **[[User Profile|Targeting#user-profile]]**

## Analytics
- [**InLocoMedia Analytics**] (Analytics)

## Sample Projects:
- This repository contains sample projects. Currently only available for Android Studio.
- To use it:
   - Download this repository
   - Open the Android Studio.
   - Select: **Open an existing Android Studio Project**
   - Browse to the downloaded file folder **inlocomedia-android-sdk/**
   - Select the **build.gradle** file
   - A popup should be shown. Press **OK** to proceed.
   - You should have a Android Studio workspace with two sample projects. 

### InLocoMedia SDK v1

 - If you use version 1.x of the InLocoMedia SDK, follow the steps [**here**](Home-v1)
 - If you are migrating from version 1.x to 2.x, follow the steps [**here**][migrating]

[In Loco Media]: http://inlocomedia.com
[AdMob]: https://s3.amazonaws.com/mobile-api/Android/v1.6/Documentation/admob_logo.png
[MoPub]: https://s3.amazonaws.com/mobile-api/Android/v1.6/Documentation/mopub_logo.png
[DFP]: https://s3.amazonaws.com/mobile-api/Android/v1.6/Documentation/dfp_logo.jpg
[migrating]: https://github.com/In-Loco-Media/inlocomedia-android-sdk/wiki/Migrating-from-v1-to-v2