##User Profile

The API uses the user profile for optimizing the advertisement target. 
We estimate most of the data but if you wish to set some information, you just need to use the lines bellow to save a new profile for your user.

```java
    UserProfile profile = new UserProfile(<age>, <Gender.MALE | Gender.FEMALE | Gender.UNDEFINED>);
    profile.saveAsDefaultUserProfile(context);
```

And to reset the saved profile, just use the piece of code bellow
```java
    UserProfile.clearDefaultUserProfile(context);
```

> If the age is not known, you can pass 0 to it. 