# Steps
1. Edit or add an Ad Unit for this ad and specify the Fluid ad size
2. Create a new Native Style
3. Create the YieldMo Placement ID variable to be used inside the script
4. Add the YM script with the placement ID variable from the last step
5. Create a new Order/Line Item and add the New Native Ad Style we just created
6. Add the Ad Unit we setup for this ad
7. Create a Native creative using the Native Ad Format
8. Add the YM Placement ID you would use in the script tag

## iOS Code
```
//YM DFP Creation Code
DFPBannerView *bannerView;
bannerView = [[DFPBannerView alloc] initWithAdSize:kGADAdSizeFluid]; //use kGADAdSizeFluid here
bannerView.frame = CGRectMake(0, 0, whateverWidthYouWant, 0); //only the width matter. set to whatever looks best for the app
bannerView.adUnitID = adUnit; //the ad unit linked to the Native Ad Format
bannerView.translatesAutoresizingMaskIntoConstraints = NO;
[bannerView setBackgroundColor:[UIColor clearColor]];
bannerView.rootViewController = self;
bannerView.delegate = self;
bannerView.adSizeDelegate = self; //this will return the size of the ad when it is loaded
GADRequest *ymAdRequest = [GADRequest request];
[bannerView loadRequest:ymAdRequest];
//GADAdSizeDelegate
-(void)adView:(GADBannerView *)bannerView willChangeAdSizeTo:(GADAdSize)size {
self.ymHeight = size.size.height; //used to adjust height of view as needed
//in our app, we have the ad as a table footer
//so we invalidate the layout so it uses the self.ymHeight variable to adjust the table footer height
[[_headlinesTable collectionViewLayout] invalidateLayout];
}
```

### Additional documentation
We also recommend reviewing Google's documentation on [native styles](https://developers.google.com/mobile-ads-sdk/docs/dfp/ios/native-styles) for iOS.

## Android Code

What follows is how one of our publishing partners got the native responsive ads working through DFP on Android.

Below is the code used to show the ad. Please note that this code is pulled from multiple classes/files in their app, so it may not work if you just copy/paste it into your own app.

```
//create the layout that will hold the ad
LinearLayout.LayoutParams lps = new LinearLayout.LayoutParams(LinearLayout.LayoutParams.MATCH_PARENT, LinearLayout.LayoutParams.WRAP_CONTENT);
RelativeLayout yieldMoAdContainer = new RelativeLayout(this);
yieldMoAdContainer.setBackgroundColor(Color.WHITE);
yieldMoAdContainer.setLayoutParams(lps);
yieldMoAdContainer.setGravity(Gravity.CENTER_HORIZONTAL);

//create the webview that will display the ad
WebView yieldMoWebView = new WebView(activity);
yieldMoWebView.setLayoutParams(lps);
yieldMoWebView.getSettings().setJavaScriptEnabled(true);
yieldMoWebView.getSettings().setDomStorageEnabled(true);

AdLoader adLoader = new AdLoader.Builder(context, "/12345678/loc-mob/example/app-news/yieldmo/footer") //ad unit in dfp
	.forCustomTemplateAd("12345678", //template id of custom native style in dfp
			new NativeCustomTemplateAd.OnCustomTemplateAdLoadedListener() {
			
				@Override
				public void onCustomTemplateAdLoaded(NativeCustomTemplateAd ad) {
					//we can't pull in the native style's template/html so we'll just recreate it here
					//this is the exact same code you would put in the native style setup in DFP
					//you might be able to pull this in dynamically somehow, but for now, we're just hard coding it
					//you can get the native ad's info by calling "ad.getText(String)" where String is the ID of the custom field in DFP
					String data = "<html><head></head><body><script src=\"mraid.js\"></script><div id=\"ym_" + ad.getText("YieldMoPlacementID") + "\" class=\"ym\"></div><script type=\"text/javascript\">(function(e,t){if(t._ym===void 0){t._ym=\"\";var m=e.createElement(\"script\");m.type=\"text/javascript\",m.async=!0,m.src=\"//static.yieldmo.com/ym.m1.js\",(e.getElementsByTagName(\"head\")[0]||e.getElementsByTagName(\"body\")[0]).appendChild(m)}else t._ym instanceof String||void 0===t._ym.chkPls||t._ym.chkPls()})(document,window);</script></body></html>";
					
					//load the html data with a URL, we're just using the station's domain
					yieldMoWebView.loadDataWithBaseURL("http://www.example.com", data, "text/html", "UTF-8", "");
					
					//record an impression through DFP (not really needed, but would allow us to see impressions in DFP as well if we wanted)
					ad.recordImpression(); 
				}
				
			},
			new NativeCustomTemplateAd.OnCustomClickListener() {
			
				@Override
				public void onCustomClick(NativeCustomTemplateAd ad, String s) {
					//do nothing here as we don't want to handle any clicks
				}
				
			})
	.withAdListener(new AdListener() {
	
		//if the ad fails to load or you need to do something when it loads, you can do so here
		@Override
		public void onAdLoaded() {
			Log.d(TAG, "SUCCESS");
		}

		@Override
		public void onAdFailedToLoad(int errorCode) {
			Log.d(TAG, "AD ERROR: " + errorCode);
		}
		
	})
	.build();

//perform the ad request
adLoader.loadAd(new PublisherAdRequest.Builder().build());

//add the webview to the container
yieldMoAdContainer.addView(yieldMoWebView);

//yieldMoAdContainer should be added to the main view before or after this
```

Below is an expanded explanation of the inline comments and the reasoning behind their choices.
 
They're using the exact same items in DFP for Android as they are for iOS. The same Native Style, the same Order, the same Creatives. Everything in DFP is setup exactly the same.
 
The problem they encountered was that for some reason on Android, using the default ad request (PublisherAdView) with an Ad Size of Fluid, would not display the ad. It would log that it found the ad, but would not display anything. They tried all sorts of ways to make this work, but just couldn’t.

During their efforts, they found something else though. They can use the AdLoader class to retrieve the Native Ad information. The only thing it doesn’t return is the actual template where the Yieldmo scripts are placed. The AdLoader is meant to let developers take the Native Ad values and render the ad however they want. In this case, the publisher just wanted to display it like a normal ad.
 
In the code, they use AdLoader to get the YieldMoPlacementID that is in DFP, then simply load a WebView with the script Yieldmo provides, replacing the placement ID in the script with what they retrieve from AdLoader. Load the webview using “loadDataWithBaseURL” and they have responsive ads. One downside to this approach is that they are hard coding in the script, meaning if it were ever to change, they would have to release updates to change it. They considered creating a new field in the Native Style to put the code in and do a find/replace for the placement ID, but this seems like it will work just fine for them.

Acknowledgements: thanks to Justin Day of Gray Television for his contributions in testing and documenting their steps.

### Additional documentation
We also recommend reviewing Google's documentation on [native styles](https://developers.google.com/mobile-ads-sdk/docs/dfp/android/native-styles) for Android.