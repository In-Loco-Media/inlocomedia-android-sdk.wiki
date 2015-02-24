Add a Order in MoPub
--
Add a new *Order* in the MoPub Web Interface:
- Select **Orders** > **Add a New Order**:

- In the *Create a New Order*:
    - Order Name: **InLocoMedia Order**
    - Advertiser: **InLocoMedia**

 ![add_order_1] 
- In the *Ad a Line Item*:
    - Name: **InLocoMedia Line Item**  
    - Type: **Network**
    - Priority: **12** 
    - Network: **Custom Native Network**
    - Class (depends of the *AdFormat*):
       - Banner: **com.inlocomedia.mediation.mopub.InLocoMediaBannerAdapter**
       - Full: **com.inlocomedia.mediation.mopub.InLocoMediaInterstitialAdapter**
    - Data *(Only for Banner)*: **{"ad_width":[AD_WIDTH], "ad_height":[AD_HEIGHT]}**

         > See the list of supported ad sizes in **[[Display Ads|Display-Ads#types]]**.
    - eCPM: ***[Contact us to get the current eCPM]***

 ![add_order_2]

- In the *Ad Unit Targeting*, select the *AdUnits* that will use mediation.

 ![add_order_3]
- Click on **Save and View**.

[add_order_1]: https://s3.amazonaws.com/mobile-api/Android/v1.7/Documentation/mopub/mopub_add_order_1.png
[add_order_2]: https://s3.amazonaws.com/mobile-api/Android/v1.7/Documentation/mopub/mopub_add_order_2.png
[add_order_3]: https://s3.amazonaws.com/mobile-api/Android/v1.7/Documentation/mopub/mopub_add_order_3.png