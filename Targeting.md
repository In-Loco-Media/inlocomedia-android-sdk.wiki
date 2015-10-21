AdRequest
===

When a AdView or a InterstitialAd is being loaded, you can pass an AdRequest to include additional parameters.
They are used to deliver better ads for that moment. 

##Keywords:
 

```java
Set<String> keywords = new HashSet<>();
keywords.add("My Keyword 1");
keywords.add("My Keyword 2");
 
AdRequest adRequest = new AdRequest();
adRequest.setKeywords(keywords);

adView.loadAd(adRequest); | interstitialAd.loadAd(adRequest)
```

##User Profile

The API uses the user profile for optimising the advertisement target. 
We estimate most of the profile but if you wish to set some information, you just need to use the lines bellow:


```java
AdRequest adRequest = new AdRequest();
adRequest.setUserProfile(new UserProfile(24, UserProfile.Gender.MALE));

adView.loadAd(adRequest); | interstitialAd.loadAd(adRequest)
```

If you do not wish to use a new AdRequest for each request, and just want to save a default profile, you just need to do the following:

```java
UserProfile profile = new UserProfile(<age>, <Gender.MALE | Gender.FEMALE | Gender.UNDEFINED>);
profile.save(context);

adView.loadAd(); | interstitialAd.loadAd()
```


> If the age is not known, you can pass 0 to it. 