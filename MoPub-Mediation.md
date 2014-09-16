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
 2. Put the **inlocomedia-adapters-[version].jar** in the ***libs*** folder of your Android project.

3. Add a MoPub Custom Native Network
--
Add a new custom native network in the MoPub Web Interface:
- Select the **Network** section;
- In Network section, click **Add a Network** button;
- In Add Network dialog, click **Custom Native Network**;
- Set the title: **InLocoMedia**
- Set the parameters for each one of ad units.
![add_custom_event]

4. Testing Integration
--
Call the *testIntegration(...)* method to check if the integration is successful.

This method will print the result of the test on the **LogCat** with the tag *InLocoMedia*.
```java
InLocoMediaUtils.testIntegration(context);
```

Supported Formats
===
The **InLocoMediaAdapter** supports the following AdMob formats:
- AdSize.BANNER
- InterstitialAd

[inlocomedia-adapters-jar]: https://s3.amazonaws.com/mobile-api/InLocoMedia-Mediation/v1.0/inlocomedia-adapters-1.0.3.jar
[add_custom_event]: https://s3.amazonaws.com/mobile-api/Android/v1.2/Documentation/add-custom-event.png