AdRequest
===

When an AdView or an InterstitialAd is being loaded, you can pass an AdRequest to include additional parameters, which are used to deliver better ads for that moment. 

##Keywords:
 

```java
Set<String> keywords = new HashSet<>();
keywords.add("My Keyword 1");
keywords.add("My Keyword 2");
 
AdRequest adRequest = new AdRequest();
adRequest.setKeywords(keywords);

adView.loadAd(adRequest) | interstitialAd.loadAd(adRequest)
```

##User Profile

The API utilizes the user profile for optimizing the advertisement target. 
We estimate most of the profile but if you wish to set some information, you just need to use one of the options below:

```java
Date birthday = /* User Birthday */
UserProfile.Gender gender = /* UserProfile.Gender.MALE | UserProfile.Gender.FEMALE | UserProfile.Gender.UNDEFINED */;
int maxAge = /* User Max Age in a Range maxAge - minAge */
int minAge = /* User Min Age in a Range maxAge - minAge */

UserProfile profile1 = new UserProfile(birthday, gender);
UserProfile profile2 = new UserProfile(birthday, minAge, maxAge);
AdRequest adRequest = new AdRequest();

adRequest.setUserProfile(profile1) | adRequest.setUserProfile(profile2);


adView.loadAd(adRequest) | interstitialAd.loadAd(adRequest);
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

adView.loadAd(adRequest) | interstitialAd.loadAd(adRequest)
```

```java
int maxAge = 45;
int minAge = 18;
UserProfile.Gender gender = UserProfile.Gender.FEMALE;

UserProfile profile = new UserProfile(gender, minAge, maxAge);
AdRequest adRequest = new AdRequest();
adRequest.setUserProfile(profile);

adView.loadAd(adRequest) | interstitialAd.loadAd(adRequest)
```

### Saving Profile
If you do not wish to use a new UserProfile for each request, and instead you just want to save a default profile, you need to do one of the following:

```java
Calendar calendar = GregorianCalendar.getInstance();
calendar.set(1891, 5, 27);
Date birthday = calendar.getTime();
UserProfile.Gender gender = UserProfile.Gender.MALE;

UserProfile profile = new UserProfile(birthday, gender);
profile.save(this);
```

```java
int maxAge = 45;
int minAge = 18;
UserProfile.Gender gender = UserProfile.Gender.FEMALE;

UserProfile profile = new UserProfile(gender, minAge, maxAge);
profile.save(this);
```