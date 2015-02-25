AdRequest
===

When a AdView or a InterstitialAd is being loaded, you can pass an AdRequest to include additional parameters. You can save the AdRequest, and it will be used in all requests your app execute.

To save a new request, all you need to do is follow the lines bellow:

```objective-c
AdRequest adRequest = new AdRequest();
adRequest.saveAsDefaultRequest(context);
```

And to reset the saved request, just use the piece of code bellow
```objetive-c
AdRequest.clearDefaultRequest(context);
```

##User Profile

The API uses the user profile for optimizing the advertisement target. 
We estimate most of the data but if you wish to set some information, you just need to use the lines bellow to save a new profile for your user.

```java
    AdRequest adRequest = new AdRequest();
    UserProfile profile = new UserProfile(<age>, <Gender.MALE | Gender.FEMALE | Gender.UNDEFINED>);
    adRequest.setUserProfile(new UserProfile(10, UserProfile.Gender.MALE));
    adRequest.saveAsDefaultRequest(context);
```

> If the age is not known, you can pass 0 to it. 