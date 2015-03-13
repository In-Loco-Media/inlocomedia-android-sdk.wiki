Mediation is a feature that lets you serve ads to your apps from multiple sources. It helps maximize your Fill Rate sending ad requests to multiple networks to ensure you find the best available network to serve ads. This guide will explain how to use the Mediation from the AdMob to also request ads from InLocoMedia. 

If you already use AdMob in your app, all you will need to do is initialize our SDK, include our adapters for AdMob network and set the configuration on the ADMob page. 
After that, all calls for each AdUnit configured will also use InLocoMedia ads.

Integration to AdMob
===
Follow the next instructions to integrate the InLocoMedia to AdMob Mediation in your project:

1. Integrate InLocoMedia SDK
---
Follow the 5 steps in the [Getting Started] (Getting-Started) to integrate the InLocoMedia SDK to your application.

2. Integrate InLocoMedia Adapters
---
The InLocoMedia-Adapters is a library that contains the adapters of the InLocoMedia for the main Ad Mediation Platforms. 

The integration is simple:

 1. Download the latest [**InLocoMedia Adapters Library**] [inlocomedia-adapters-jar];
 2. Put the **inlocomedia-adapters-admob-[version].jar** in the ***libs*** folder of your Android project.
 3. Select your application from the All apps list on the left-hand side.
 4. Click Edit mediation to the right of the ad unit you want to modify.
![edit_mediation]
 5. Click + New ad network.
 6. Add ad network(s).

3. Add an AdMob Custom Event
--
Sign in to your AdMob account at https://apps.admob.com[admob]
Click the Monetize tab.
Select your application from the All apps list on the left-hand side.
Click Edit mediation to the right of the ad unit you want to modify.


Add a new [custom event] [custom_event_guide] in the AdMob Web Interface with these attributes:
- Class Name: **com.inlocomedia.mediation.admob.InLocoMediaAdapter** 
- Label: **InLocoMedia**

![add_custom_event]

Supported Formats
===
The **InLocoMediaAdapter** supports the following AdMob formats:
- Standard Banner
- Large Banner
- IAB Full-Size Banner
- IAB Leaderboard
- Smart Banner
- InterstitialAd

Proguard
---
Check [here][proguard] for the necessary proguard exceptions that are needed

[inlocomedia-adapters-jar]: https://s3.amazonaws.com/mobile-api/Android/Latest/inlocomedia-adapters-admob-1.2.2.jar
[add_custom_event]: https://s3.amazonaws.com/mobile-api/Android/v1.4/Documentation/add-custom-event.png
[custom_event_guide]: https://support.google.com/admob/v2/answer/3083407
[proguard]: https://github.com/In-Loco-Media/inlocomedia-android-sdk/wiki/Getting-Started#proguard
[admob]: https://apps.admob.com/
[edit_mediation]: sasd