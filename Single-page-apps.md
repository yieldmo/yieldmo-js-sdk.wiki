# Integrating Yieldmo Ads

In a standard implementation, Yieldmo ad placements are meant to be used once per hard page refresh. For those publishers using a Single Page App style implementation (no hard refresh used to show new content), Yieldmo has devised a public API method to request new ads for placements that are already on the page.

For a sample single-page app using Yieldmo placements, visit our test page here (be sure to emulate a mobile device).

Implementation on SPA sites is relatively straightforward. The steps are:

* Implement the placement as a [regular, code-on-page unit](Simple-page)
* Now that you've loaded in the JS SDK and have `div` containers (placements) on the page with ads, you may request as many more "pageviews" as desired by invoking the following public method in your javascript code:

```js
// Where '12345678901' and '987654321098' are your placement IDs
window._ym.requestPageView(['12345678901', '987654321098']);
```

* [Example page](http://test.yieldmo.com/example_pages/publisher/infinite_scroll/request_pageview2.html)

## Notes

* It is a best practice to leave the `window._ym` object unaltered, after it is loaded. Removing, deleting or modifying it in any way from the window object may result in unexpected behavior. Removing it will also break your ability to use the `requestPageView` API method.
* Be mindful of calling this public method as doing so generates a brand new pageview each and every time. To ensure that this is working, please look for network requests going out to the `ads.yieldmo.com` endpoint.

## Next Steps

After implementation, please sync up with your operations contact at Yieldmo so they may finalize the QA and launch process.