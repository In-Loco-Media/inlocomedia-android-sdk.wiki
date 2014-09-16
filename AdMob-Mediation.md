Integration to AdMob
===
Follow the next instructions to integrate the InLocoMedia to AdMob Mediation in your project:

1. Integrate Ubee SDK
---
Follow the 5 steps in the [Getting Started] (Getting-Started) to integrate the Ubee SDK to your application.

2. Integrate InLocoMedia Adapters
---
The InLocoMedia-Adapters is a library that contains the adapters of the InLocoMedia for the main Ad Mediation Platforms. 

The integration is simple:

 1. Download the latest [**InLocoMedia Adapters Library**] [inlocomedia-adapters-jar];
 2. Put the **inlocomedia-adapters-[version].jar** in the ***libs*** folder of your Android project.

3. Add an AdMob Custom Event
--
Add a new custom event in the AdMob Web Interface with these attributes:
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

[inlocomedia-adapters-jar]: https://s3.amazonaws.com/mobile-api/InLocoMedia-Mediation/v1.1/inlocomedia-adapters-1.1.jar
[add_custom_event]: https://s3.amazonaws.com/mobile-api/Android/v1.4/Documentation/add-custom-event.png