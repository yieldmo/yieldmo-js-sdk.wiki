Just like publishers, advertisers around the web are also already using our conversion script tag on their retail pages, in order to track conversions and leads alike.

Yieldmo allows advertisers to track leads, intentions, and conversions. There are three ways to integrate conversion tracking:

* **Yieldmo IIFE(Immediately-Invoked Function Expression) Script** (Basic Solution): you can fire off a conversion tracking call by simply dropping your Yieldmo IIFE JavaScript tag into the head of the page. As soon as it is parsed by the browser, it will make a conversion call to Yieldmo's tracker.
* [Yieldmo SDK "track" method](http://gitlab.aws.in.yieldmo.com/yieldmo/js-sdk-docs#method-2-advertiser) (Advanced Solution): load the Yieldmo Advertiser SDK into your site and invoke the public track tracking method at any given time. This is a great solution if you need to do some logic before tracking a conversion, or if your site is a single-page application (SPA).
* [Yieldmo PostBack URL](http://gitlab.aws.in.yieldmo.com/yieldmo/js-sdk-docs#method-3-advertiser): you can implement the conversion tracking by using Yieldmo’s PostBack URL directly, with JavaScript, HTTP request,  tag, etc.

## Yieldmo IIFE:

[Example Page. Please make sure you emulate a mobile device](http://test.yieldmo.com/example_pages/advertiser/adv_conversion_iife.html)

If you'd like a simple solution to track a conversion as soon as your page loads (usually for a checkout or confirmation page), you may use our IIFE script.

> **Important**: You should add this code just before the closing `</body>` tag.

There are 2 ways to get the conversion tag:

* You may get in touch with our Operations team to get the tag
* You may use our [Admin portal](https://admin.yieldmo.com) to generate the tag

Here is a sample of what that conversion tag may look like: 

````
<!-- BEGIN Yieldmo IIFE Conversion Script -->
<script>
  /* DO NOT MODIFY CODE BELOW */
  (function(){
    var __yms, __p;
    __p = document.body || document.head;
    __yms = document.createElement('script');
    __yms.async = true;
    __yms.src = '//static.yieldmo.com/ym.adv.min.js';
    __yms.className = 'ym-adv';
    if(__p && !window['___ym']) __p.appendChild(__yms);
  })();
     
  window['_ymq'] = window._ymq || [];
  /* DO NOT MODIFY CODE ABOVE */
  
  /**
   * You may modify the code below to to include custom fields that you 
   * (the advertiser) use in your business, please refer to the docs for more info.
   * 
   * NOTE: Notice how the block in the <noscript> area contains the same
   * params as in the line of code right below this comment.
   */
  window['_ymq'].push(['lead', '9876987698769876', {
    'price': '100.00',
    'currency': 'USD',
    'color': 'red',
    'size': 'large'
  }]);
     
</script>
<noscript>
  <img height="1" width="1" alt="" style="display:none" src="https://tkr.yieldmo.com/t_adt/adt?ymi=1&amp;conversion_type=lead&amp;ymadvid=9876987698769876&amp;price=100.00&amp;currency=USD&amp;color=red&amp;size=large" />
</noscript>
<!-- END Yieldmo IIFE Conversion Script -->
````

You would need to modify parts of the script in the `.push` call in the code above to be custom tailored to suit your account's needs.

In the event that JavasScript is disabled or not allowed, you would also need to manually update the `<noscript>` part to reflect what you'd like to pass on to us. Note that the `<noscript>` portion is not required, but is there in case you need a plain HTTP request to mark a conversion.

Now let's look at the `.push` call above in closer detail. The parameter being passed into the 'push' call is an array with three items/positions:

* The **first position** in the array is the **conversion_type** that Yieldmo will receive. This can read "sale", "transaction", "checkout", or anything that suits your business needs.
> Note: Please ensure you communicate the conversion types you wish to track to your Yieldmo Account Manager or directly implement them as reportable conversions in Yieldmo Admin so these events are displayed in reports. 
* The **second position** in the array is the **ymadvid**, which is your custom advertiser ID, which your Account Manager will provide to you.
* The **third position** in the array is a simple object containing a key-value pair of added metadata. You may add in price, size, color, name, e-mail address, quite literally anything you'd like to track along with the conversion. Yieldmo will grab this data and hold onto it for you. Please be aware that object can ONLY be a 1-level key/value pair of data. We currently do not support nesting other arrays or objects into the object.

#### Support for More Than One Conversion Call

If you'd like to track more than one event on the same pageload using the IIFE method, we recommend using the API method (detailed below in [Method 2](#method-2-advertiser)).

In case that is not a viable option, you may still use the IIFE method to invoke additional tracking calls, such as "intent" and "color selection", and "added to cart".

To do this, you'll have to initially track a conversion event by including the entire script. This will download the Yieldmo library and keep it in the current window's context until the next page refresh.

Then, simply add another .push call (or a series of push calls if you must track multiple actions at the same time), followed by an invocation of our `window['___ym']['exec']()` method.

> **Note**: It is important to call the 'exec' function mentioned above. Failing to do so will result in your conversion data not being persisted back to Yieldmo.


<a name="method-2-advertiser"></a>
## Method 2 - "Track" Method, On-demand
[Example Page. Please ensure you emulate a mobile device](http://test.yieldmo.com/example_pages/advertiser/adv_api.html)

This solution is for clients that may not want to immediately invoke a conversion call, such as on a single-page application style site. In order to make the Yieldmo Advertiser SDK available, you first need to load it into your page.

Using the expression below, place it just before the ending `</head>` tag on your page. This will guarantee that Yieldmo's SDK will be loaded and ready for you to track your events.

1. Include Yieldmo's Advertiser SDK Lib by adding the following to your page (it's best to add it just before your closing `</head>` tag): `<script src="//static.yieldmo.com/ym.adv.min.js" async="true"></script>`
1. Then, when your user converts or does a transaction that you'd like to track, simply call our "track" method, like so:

````
...
  window.___ym.track('lead', '9876987698769876', {
    'price': 150.00,
    'currency': 'USD'
  });
...
````

Just like the IIFE push method (Method 1), the parameters follow the same convention:

* **The first position** [required] is the type of conversion ("sale", "lead", "interest")
* **The second position** [required] is your Yieldmo Advertiser ID.
* **The third position** [optional] is a key-value object of metadata that will be serialized and sent along with the tracked conversion.

> Please Note: The `window.___ym` object has three underscores. You would need need to access this object any time you you would like to interact with the Yieldmo Advertiser API.

<a name="method-3-advertiser"></a>
## Method 3 - Postback URL

Alternatively, you may implement the conversion tracking by directly calling Yieldmo’s Postback URL, either using the secure or insecure URLs below:

Plain HTTP:
````
http://tkr.yieldmo.com/t_adt/adt?click_id={click_id}&conversion_type=lead
````

Secure HTTPS:
````
https://tkr.yieldmo.com/t_adt/adt?click_id={click_id}&conversion_type=lead
````

The only required field is the `click_id`, which should be populated with the `click_id` that generated the conversion. Optionally, you may pass the conversion type parameter, which can be anything you choose (e.g., lead, sign-up, purchase, etc.). If the conversion type is not provided, Yieldmo will default to categorizing the conversion as an install.

Here is the full list of parameters accepted using the Yieldmo Postback URL:

| Parameter   |     Description     |
|:----------:|:-------------:|
|click_id (required)|A unique string for each click delivered.|
|conversion_type|Label for conversion generated (e.g., lead, signup, purchase).|
|sale_amount|Revenue generated from the conversion in decimals (e.g., 10, 20.00).|
|currency|The currency used by the user. (e.g., USD, CAN, EUR, etc.)|
|device_id|For iOS, an alphanumeric string unique to each device based on various hardware details. For Android, the unique device ID - the IMEI for GSM and the MEID or ESN for CDMA phones.|
|android_id|A 64-bit number (as a hex string) that is randomly generated on the device's first boot and should remain constant for the lifetime of the device.|
|mac_address|The MAC address of the phone’s wifi adapter formatted as upper case with colons.|
|odin|The ODIN of the device which is the the MAC address of the phone's wifi adapter in a binary array and then hashed with SHA1 algorithm.|
|open_udid|The OpenUDID of the device.|
|ios_ifa|Apple’s advertiser identifier with iOS 6+. The ASIdentifierManager class in iOS provides apps with access to an identifier that can be used only for serving advertisements.|
|ios_ad_tracking|If the ios_ifa parameter is going to be used, then ios_ad_tracking parameter must be specified to indicate whether the user has limited ads; 0 being limited.|
|ios_ad_tracking_disabled|Opposite of the above with 1 being ad tracking disabled.|
|device_brand|OS for user's device (phone) such as "Apple" or "Samsung".|
|device_model|Model for the user's device (phone) recorded on conversion such as "Droid Pro".|
|device_carrier|Carrier (service provider) for the device such as "Verizon Wireless".|
|package_name|For Android, name of the package such as "com.zynga.words". For iOS, the bundle ID value such as “app.facebook.com”.|
|conversion_timestamp|Time of conversion formatted as UNIX timestamp.|

#### The `click_id` parameter
When the advertiser SDK is implemented on a page, regardless of the method of usage, the script will look for `click_id` from the current URL and if it is found, it will send that `click_id` back to Yieldmo, along with the other conversion metadata mentioned above. If no `click_id` is found in the conversion page URL, the Yieldmo backend system will attempt to match the conversion in a series of other ways based on other captured metadata from the user at the time of the conversion.

Having said that, if you have a multi-page e-commerce solution, the preferred implementation is to carry the `click_id` through the entire customer experience so that Yieldmo is able to grab the `click_id` at the time of conversion (typically at the checkout page or something similar).

<a name="retargeting"></a>
#### Using Conversion Data for Retargeting/Remarketing
If you have retargeting turned on, and would like to use the conversion call to mark/retarget users across the Yieldmo network, you'll have to prefix all of your properties passed into the **third array position discussed above** with `ym-`. This will tell Yieldmo that you intend on having us retarget that user with that particular product you've sent back to us.

Similar to Method 1, here is snippet of conversion code that passes retargeting data:

````
<script>
  /* DO NOT MODIFY CODE BELOW */
  (function(){
    var __yms, __p;
    __p = document.body || document.head;
    __yms = document.createElement('script');
    __yms.async = true;
    __yms.src = '//static.yieldmo.com/ym.adv.min.js';
    __yms.className = 'ym-adv';
    if(__p && !window['___ym']) __p.appendChild(__yms);
  })();
    
  window['_ymq'] = window._ymq || [];
  /* DO NOT MODIFY CODE ABOVE */
  
  /**
   * You may modify the code below to to include custom fields that you 
   * (the advertiser) use in your business, please refer to the docs for more info.
   * 
   * NOTE: In order to denote a property that you'd like Yieldmo to use in the
   * retargeting process, please prefix your property keys with "ym-", like the example
   * below. If it is not tagged with "ym-", we will ignore the value unless
   * otherwise told to keep it around.
   */
  window['_ymq'].push(['shoppingcart', '9876987698769876', {
    'ym-order-id': '9876598765',
    'ym-order-total': '1234.56',
    'ym-currency': 'USD',
    'ym-item-ids': '5123412,41588172,55777122989',
    'ym-category': 'shoes'
  }]);
  
</script>
````

> **Note**: You must prefix **all** custom metadata properties with `ym-` in order for Yieldmo to successfully retarget your users.

#### Support for More Than One Retargeting Call

If you'd like to track more than one re-marketing event on the same page load, such as "intent", "color selection", and "added to cart", you may queue/stack up these events to be pushed to Yieldmo at any time in your site's flow.

To do this, you'll have to initially track a conversion event by including the entire script. This will download the Yieldmo library and keep it in the current window's context until the next page refresh.

Then, simply add another .push call (or a series of push calls if you must track multiple actions at the same time), followed by an invocation of our `window['___ym']['exec']()` method. Here's what it would roughly look like in code:

````
window['_ymq'].push(['color_selection', '9876987698769876', {
  'color': 'red',
  'item-ids': '817872785987'
}]);

window['_ymq'].push(['size_selection', '9876987698769876', {
  'size': 'large',
  'item-ids': '817872785987'
}]);

// ...finally re-execute Yieldmo
window.['___ym']['exec']();
````

Here's a [sample page (please ensure that you emulate a mobile device)](http://test.yieldmo.com/example_pages/advertiser/adv_multi_conversion_iife.html) that will exemplify how you would call additional conversion calls while still retargeting the user.


#### Examples of Custom Retarget Fields

| Name   |     Description     |    Example   |   Required/Optional   |
|----------|:-------------:|:--------------:|:------------:|
|ym-category|The product or item category.|'shoes'|Optional|
|ym-order-id|The Order ID for the purchase.|‘5353556541’|Optional|
|ym-item-ids|The ID of the item, which should match the product or service ID in a product feed. Can include multiple values, which should be delimited by a comma.|‘123123,125252’ or '412424'|Optional|
|ym-order-total|The total price of all items selected, including tax and shipping.|'100'|Optional|
|ym-currency|The currency used by the user.|'USD' or 'CAN'|Optional|
|ym-kw|Keywords that a user entered while searching for a product|'mens shoes'|Optional|
