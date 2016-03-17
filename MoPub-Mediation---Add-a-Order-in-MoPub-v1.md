3. Add an Order in MoPub
--
Add a new *Order* and *Line Item* in the MoPub Web Interface.

#### 3.1. Create a new Order
- Select **Orders** > **Add a New Order**

 ![add_order]

- In the *Create a New Order*:
    - Order Name: **InLocoMedia Order**
    - Advertiser: **InLocoMedia**

 ![add_order_1] 

#### 3.2. Create a new Line Item
You must create a new *Line Item* for each one *AdFormat* used in your app.
- For *Banner*:
    - Name: **Banner Line Item**
    - Type: **Network**
    - Priority: **12** 
    - Network: **Custom Native Network**
    - Class: **com.inlocomedia.mediation.mopub.InLocoMediaBannerAdapter**
    - Data: **{"ad_width":[AD_WIDTH], "ad_height":[AD_HEIGHT]}**
           
          > See the list of **[[supported ad sizes|Display-Ads#types]]**.
    - eCPM: *[Contact us to get the current eCPM]*

- For *Fullscreen*:
    - Name: **Interstitial Line Item**
    - Type: **Network**
    - Priority: **12** 
    - Network: **Custom Native Network**
    - Class: **com.inlocomedia.mediation.mopub.InLocoMediaInterstitialAdapter**
    - Data: *[empty]*
    - eCPM: *[Contact us to get the current eCPM]*

 ![add_order_2]

#### 3.3. Set the Ad Unit Targeting
- Select the *AdUnits* according of the *AdFormat* specified in the *Line Item*.

 ![add_order_3]
- Click on **Save and View**.

[add_order]: https://s3.amazonaws.com/mobile-api/Android/v1.7/Documentation/mopub/mopub_add_order.png
[add_order_1]: https://s3.amazonaws.com/mobile-api/Android/v1.7/Documentation/mopub/mopub_add_order_1.png
[add_order_2]: https://s3.amazonaws.com/mobile-api/Android/v1.7/Documentation/mopub/mopub_add_order_2.png
[add_order_3]: https://s3.amazonaws.com/mobile-api/Android/v1.7/Documentation/mopub/mopub_add_order_3.png