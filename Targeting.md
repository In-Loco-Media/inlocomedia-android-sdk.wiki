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
Date birthday = /* User Birthday */
UserProfile.Gender gender = /* UserProfile.Gender.MALE | UserProfile.Gender.FEMALE | UserProfile.Gender.UNDEFINED */;

UserProfile profile = new UserProfile(birthday, gender);
AdRequest adRequest = new AdRequest();
adRequest.setUserProfile(profile);


adView.loadAd(adRequest); | interstitialAd.loadAd(adRequest)
```

For Example:

```java
Calendar calendar = GregorianCalendar.getInstance();
calendar.set(1891, 5, 27);
Date birthday = calendar.getTime();
UserProfile.Gender gender = UserProfile.Gender.MALE;

UserProfile profile = new UserProfile(birthday, gender);
AdRequest adRequest = new AdRequest();
adRequest.setUserProfile(profile);

adView.loadAd(adRequest); | interstitialAd.loadAd(adRequest)
```
### Saving Profile
If you do not wish to use a new AdRequest for each request, and just want to save a default profile, you just need to do the following:

```java
Calendar calendar = GregorianCalendar.getInstance();
calendar.set(1891, 5, 27);
Date birthday = calendar.getTime();
UserProfile.Gender gender = UserProfile.Gender.MALE;

UserProfile profile = new UserProfile(birthday, gender);
profile.save(this);
```


> If the age is not known, you can pass 0 to it. 