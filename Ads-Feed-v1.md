> ###**This format does not monetize advertisement by impression**

You can choose to fill a ListView or ViewPager with advertisements. For that, you just need to use the **AdvertisementFeedAdapter**.

###AdvertisementFeedAdapter
The AdvertismentFeedAdapter extends the BaseAdapter of the Android API. With this adapter you can request advertisements in batch with pagination.

###Steps:

- Instantiate **AdvertisementFeedAdapter** with the type of advertisement you wish, and the number of entries to be fetched after each requested page (it's 10 by default);

- Set the **OnAdvertisementFeedListener** to listen the callbacks of the **AdvertisementFeedAdapter**;

- Call **fetchNextPage()** method every time you wish to load a new page.
 > Do not forget to show some loading to notify your user.


###Example

```java
public class FeedAdActivity extends ListActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.<layout_with_a_list_view>);
        ListView listView = (ListView) findViewById(R.id.<your_list_view_id>);

        final AdvertisementFeedAdapter adAdapter = new AdvertisementFeedAdapter(this, AdType.NATIVE_SMALL, R.layout.<your_layout_with_native_small>, 15);
        adAdapter.setAdFeedListener(new AdFeedListener() {
            @Override
            public void onPageLoaded(int page) {
                Toast.makeText(MainActivity.this, "Page " + page + " loaded.", Toast.LENGTH_SHORT).show();
            }

            @Override
            public void onAdvertisementUnavailable() {
                Toast.makeText(MainActivity.this, "No ad available", Toast.LENGTH_SHORT).show();
            }
        });
        
        listView.setAdapter(adAdapter);

        getListView().setOnScrollListener(new OnScrollListener() {
            @Override
            public void onScrollStateChanged(AbsListView view, int scrollState) {
                // do nothing
            }

            @Override
            public void onScroll(AbsListView view, int firstVisibleItem, int visibleItemCount, int totalItemCount) {
                // last item is visible
                if (firstVisibleItem + visibleItemCount == totalItemCount - 1) {
                    adAdapter.fetchNextPage();
                }
            }
        });
    }
}
```
> The layout that need to be set is one what **must** contain an AdvertisementView of the same kind as the type you pass on the constructor. Check out the [DisplayAd][display_ads_xml_creation] or [NativeAd][native_ads_xml_creation] pages if you do not know how to create the layout with an advertisement view.

[native_ads_xml_creation]: https://github.com/ubee/ubee-ads-example/wiki/Native-Ads#usage
[display_ads_xml_creation]: https://github.com/ubee/ubee-ads-example/wiki/Display-Ads#usage