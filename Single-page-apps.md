# Integrating Yieldmo Ads

In a standard implementation, Yieldmo ad placements are meant to be used once per hard page refresh. For those publishers using a single-page implementation (no hard refresh used to show new content), Yieldmo has devised a public API method to request new ads for placements that are already on the page.

For a sample single-page app using Yieldmo placements, visit our test page here (be sure to emulate a mobile device).
Implementation on SPA sites is relatively straightforward. First, implement the placement as a normal, code-on-page unit. Now that you've loaded in the JS SDK and have div containers (placements) on the page with ads, you may request as many more pageviews as desired by invoking the following public method:

```html
window._ym.requestPageView(['12345678901’, '987654321098’]);
```

## Notes

* It is best practice to leave the window._ym object after it is loaded. Removing or deleting it from the window object may result in unexpected behavior. Removing it will also break your ability to use the requestPageView API method.
* Be mindful of calling this public method as doing so generates a brand new pageview each and every time. To check your work, please look out for requests going out to the ads.yieldmo.com.