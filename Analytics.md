Data Collecting
---
**This section is intended only for those who will only enable only the data collection mode, without the usage of ads.**

Integration:
---
* Follow the first 5 steps on the [Getting Started](Getting-Started) section.
* Enable the SDK verbose mode as shown [here] (Getting-Started#verbose-mode).
* With the log enabled, check if the following message, under the InLocoMedia tag, is shown on your LogCat.
```
InLocoMedia: Location Received. [Indoor:true|false] [Outdoor:true|false] [Known retail:true|false]
```

> Remember to check if there is any warning or error message also under the InLocoMedia tag, since anything missing or unadvised will be shown there.


Extras
---
The example above is unnecessary on most cases. If you want to get the location for the user current position, you can do as shown below:

```java
 InLocoMedia.requestLocation(this, new LocationListener() {
     @Override
     public void onLocationReceived(final Location location) {
         //Location Received
     }

     @Override
     public void onLocationError(final LocationError locationError) {
         //Location unavailable
     }
});
```