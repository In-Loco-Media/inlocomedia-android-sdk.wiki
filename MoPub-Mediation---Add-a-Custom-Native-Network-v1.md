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

> See the list of supported ad sizes in **[[Display Ads|Display-Ads-v1#types]]**.

[add_custom_native_network]: https://s3.amazonaws.com/mobile-api/InLocoMedia-Mediation/docs/add-custom-native-network.jpg