Integration to MoPub
===
Follow the next instructions to integrate the InLocoMedia to MoPub Mediation in your project:

> Supporting Banner and Intestitial mediation

1. Integrate Ubee SDK
---
Follow the 5 steps in the [Getting Started] (Getting-Started) to integrate the Ubee SDK to your application.

2. Integrate InLocoMedia Adapters
---
The InLocoMedia-Adapters is a library that contains the adapters of the InLocoMedia for the main Ad Mediation Platforms. 

The integration is simple:

 1. Download the latest [**InLocoMedia Adapters Library**] [latest_library];
 2. Put the **inlocomedia-adapters-mopub-[version].jar** in the ***libs*** folder of your Android project.

3. Add an Order in MoPub
--
Add a new *Order* and *Line Item* in the MoPub Web Interface.

### 3.1. Create an Order
- Select **Orders** > **Add a New Order**

 ![add_order]

- In the *Create a New Order*:
    - Order Name: **InLocoMedia Order**
    - Advertiser: **InLocoMedia**

 ![add_order_1] 

### 3.2. Create a new Line Item
You must create a new *Line Item* for each one *AdFormat* used in your app.
- For *Banner*:
    - Name: **InLocoMedia Banner Line Item**
    - Type: **Network**
    - Priority: **12** 
    - Network: **Custom Native Network**
    - Class: **com.inlocomedia.mediation.mopub.InLocoMediaBannerAdapter**
    - Data: **{"ad_width":[AD_WIDTH], "ad_height":[AD_HEIGHT]}**
           
          > See the list of **[[supported ad sizes|Display-Ads#types]]**.
    - eCPM: *[Contact us to get the current eCPM]*

- For *Fullscreen*:
    - Name: **InLocoMedia Interstitial Line Item**
    - Type: **Network**
    - Priority: **12** 
    - Network: **Custom Native Network**
    - Class: **com.inlocomedia.mediation.mopub.InLocoMediaInterstitialAdapter**
    - Data: *[empty]*
    - eCPM: *[Contact us to get the current eCPM]*

- For *NativeAds*:
    - Name: **InLocoMedia Native Line Item**
    - Type: **Network**
    - Priority: **12** 
    - Network: **Custom Native Network**
    - Class: **com.inlocomedia.mediation.mopub.InLocoMediaNativeAdapter**
    - Data: *[empty]*
    - eCPM: *[Contact us to get the current eCPM]*

- Example: 
 ![add_order_2]

### 3.3. Set the Ad Unit Targeting
- Select the *AdUnits* according of the *AdFormat* specified in the *Line Item*.

 ![add_order_3]
- Click on **Save and View**.

5. Proguard
===
Check [here][proguard] for the proguard exceptions that are needed

Compatibility
===
If you are having trouble, verify if you are using the correct mediation version for the current SDK you are using


|     Mediation Version     |       SDK Version       |
|---------------------------|-------------------------|
|           [1.4.1]         |        1.12.+           |
|           [1.3.0]         |        1.10.+           |
|           [1.2.4]         |        1.8~1.9.3        |
|           [1.2.3]         |        1.7~1.7.7        |

[1.2.3]: https://s3.amazonaws.com/mobile-api/Android/InLocoMedia-Mediation/v1.2.3/inlocomedia-adapters-mopub-1.2.3.jar
[1.2.4]: https://s3.amazonaws.com/mobile-api/Android/InLocoMedia-Mediation/v1.2.4/inlocomedia-adapters-mopub-1.2.4.jar
[1.3.0]: https://s3.amazonaws.com/mobile-api/Android/InLocoMedia-Mediation/1.3/inlocomedia-adapters-mopub-1.3.0.jar
[1.4.1]: https://s3.amazonaws.com/mobile-api/Android/InLocoMedia-Mediation/1.4/1.4.1/inlocomedia-adapters-mopub-1.4.1.jar
[latest_library]: https://s3.amazonaws.com/mobile-api/Android/InLocoMedia-Mediation/1.3/inlocomedia-adapters-mopub-1.4.1.jar

[proguard]: https://github.com/In-Loco-Media/inlocomedia-android-sdk/wiki/Getting-Started#proguard
[add_order]: https://s3.amazonaws.com/mobile-api/Android/v1.7/Documentation/mopub/mopub_add_order.png
[add_order_1]: https://s3.amazonaws.com/mobile-api/Android/v1.7/Documentation/mopub/mopub_add_order_1.png
[add_order_2]: https://s3.amazonaws.com/mobile-api/Android/v1.7/Documentation/mopub/mopub_add_order_2.png
[add_order_3]: https://s3.amazonaws.com/mobile-api/Android/v1.7/Documentation/mopub/mopub_add_order_3.png
[inlocomedia-adapters-jar]: https://s3.amazonaws.com/mobile-api/Android/Latest/inlocomedia-adapters-mopub-1.2.2.jar