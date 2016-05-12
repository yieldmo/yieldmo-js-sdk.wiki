Just like publishers, advertisers around the web are also already using our conversion script tag on their retail pages, in order to track conversions and leads alike.

Yieldmo allows advertisers to track leads, intentions, and conversions. There are three ways to integrate conversion tracking:

* **Yieldmo IIFE(Immediately-Invoked Function Expression) Script** (Basic Solution): you can fire off a conversion tracking call by simply dropping your Yieldmo IIFE JavaScript tag into the head of the page. As soon as it is parsed by the browser, it will make a conversion call to Yieldmo's tracker.
* [Yieldmo SDK "track" method](http://gitlab.aws.in.yieldmo.com/yieldmo/js-sdk-docs#method-2-advertiser) (Advanced Solution): load the Yieldmo Advertiser SDK into your site and invoke the public track tracking method at any given time. This is a great solution if you need to do some logic before tracking a conversion, or if your site is a single-page application (SPA).
* [Yieldmo PostBack URL](http://gitlab.aws.in.yieldmo.com/yieldmo/js-sdk-docs#method-3-advertiser): you can implement the conversion tracking by using Yieldmo’s PostBack URL directly, with JavaScript, HTTP request,  tag, etc.

## Yieldmo IIFE:

[Example Page, emulate mobile](http://test.yieldmo.com/example_pages/advertiser/adv_conversion_iife.html)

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
