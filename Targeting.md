AdRequest
===

When a AdView or a InterstitialAd is being loaded, you can pass an AdRequest to include additional parameters.

##User Profile

The API uses the user profile for optimising the advertisement target. 
We estimate most of the data but if you wish to set some information, you just need to use the lines bellow to save a new profile for your user.

```java
UserProfile profile = new UserProfile(<age>, <Gender.MALE | Gender.FEMALE | Gender.UNDEFINED>);
profile.save(context);
```

> If the age is not known, you can pass 0 to it. 