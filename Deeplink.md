# Not available in production yet!

Whenever an advertisement is clicked, it will throw an url that was set in the advertisement url parameter at the campaign creation (as shown on the image below). If you wish to open anything in your own app, you should execute the following steps.

![ads_create_ad_url]

First, at the moment of advertising, you must set an url with the parameters you wish to receive in your app.
```
<url_scheme>://<first_param_key>=<first_param_value>&<second_param_key>=<second_param_value>
```
Example:
```
ubee://?id=product_id&name=product_name
```
> Tip: You can use the whole [URI Scheme](http://en.wikipedia.org/wiki/URI_scheme) if you wish for differents activities to be opened

####Usage

Add the following lines on your AndroidManifest.xml file
```xml
<application>
[...]
    <activity android:name="<Your_Activity>" >
        <intent-filter>
            <category android:name="android.intent.category.DEFAULT" />
            <action android:name="in.ubee.action.AD_CLICK" />
            <data android:scheme="<url_scheme>"/>
        </intent-filter>
    </activity>
</application>
```

And the following lines in your activity. 
```java
public class <Your_Activity> extends Activity {

    @Override
	protected void onCreate(Bundle savedInstanceState) {
		super.onCreate(savedInstanceState);
        
		if (this.getIntent().getAction().equals(in.ubee.api.Ubee.ACTION_AD_CLICK)) {
			Uri uri = this.getIntent().getData();
			String param = uri.getQueryParameter("your_parameter_key");
		}
	}
}
```

[ads_create_ad_url]: https://s3.amazonaws.com/mobile-api/Documentation/ads_create_advertisement_url.png