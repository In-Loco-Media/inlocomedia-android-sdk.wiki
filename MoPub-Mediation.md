Integration to MoPub
===
Follow the next instructions to integrate the InLocoMedia to MoPub Mediation in your project:

1. Integrate Ubee SDK
---
Follow the 5 steps in the [Getting Started] (Getting-Started) to integrate the Ubee SDK to your application.

2. Integrate InLocoMedia Adapters
---
The InLocoMedia-Adapters is a library that contains the adapters of the InLocoMedia for the main Ad Mediation Platforms. 

The integration is simple:

 1. Download the latest [**InLocoMedia Adapters Library**] [inlocomedia-adapters-jar];
 2. Put the **inlocomedia-adapters-mopub-[version].jar** in the ***libs*** folder of your Android project.

3. Add a Custom Native Network on MoPub
--
Add a new Custom Native Network in the MoPub Web Interface:
- Select **Networks** > **Add a Network** > **Custom Native Network**:
![add_custom_native_network]
- In the Setup Custom Native Network, set the title: **InLocoMedia**.
- For each *AdUnit*, set the **Custom Event Class** and **Custom Event Class Data**, according of its *AdFormat*:
    - Full:
      - Custom Event Class: **com.inlocomedia.mediation.mopub.InLocoMediaInterstitialAdapter**

    - Banner:
      - Custom Event Class: **com.inlocomedia.mediation.mopub.InLocoMediaBannerAdapter**
      - Custom Event Class Data: **{"ad_width":[AD_WIDTH], "ad_height":[AD_HEIGHT]}**

> See the list of supported ad sizes in **[[Display Ads|Display-Ads#types]]**.

[inlocomedia-adapters-jar]: https://s3.amazonaws.com/mobile-api/Android/Latest/inlocomedia-adapters-mopub-v1.2.1.jar
[add_custom_native_network]: https://s3.amazonaws.com/mobile-api/InLocoMedia-Mediation/docs/add-custom-native-network.jpg