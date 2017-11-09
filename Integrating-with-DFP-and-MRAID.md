# Steps
1. Edit or add an Ad Unit for this ad and specify the Fluid ad size
2. Create a new Native Style
3. Create the YieldMo Placement ID variable to be used inside the script
4. Add the YM script with the placement ID variable from the last step
5. Create a new Order/Line Item and add the New Native Ad Style we just created
6. Add the Ad Unit we setup for this ad
7. Create a Native creative using the Native Ad Format
8. Add the YM Placement ID you would use in the script tag

iOS Code:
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