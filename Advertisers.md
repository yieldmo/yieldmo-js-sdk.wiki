# Advertisers

[Example Page, emulate mobile](http://test.yieldmo.com/example_pages/advertiser/adv_conversion_iife.html)

To track a conversion as soon as your page loads (usually for a checkout or confirmation page), you may use our script.

> **Important**: You should add this code just before the closing `</body>` tag.

Please consult your account manager to get a copy of the conversion tag. Here is a sample of what a conversion tag may look like: 

````
<!-- BEGIN Yieldmo Conversion Script -->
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
   * Please refer to https://github.com/yieldmo/yieldmo-js-sdk/wiki/Advertisers for documentation.
   */

  /* Do not copy paste this code. Please get your code from your Yieldmo Account Manager. */
  window['_ymq'].push(['lead', '<your advertiser ID>', {
    'price': '100.00',
    'currency': 'USD',
    'color': 'red',
    'size': 'large'
  }]);
     
</script>
<noscript>
  <img height="1" width="1" alt="" style="display:none" src="https://tkr.yieldmo.com/t_adt/adt?ymi=1&amp;conversion_type=lead&amp;ymadvid=9876987698769876&amp;price=100.00&amp;currency=USD&amp;color=red&amp;size=large" />
</noscript>
<!-- END Yieldmo Conversion Script -->
````

The `.push` call in the code above contains parts of the script that are specific to your account's needs. Please ensure that you update the `<noscript>` part to reflect what you'd like to send to us, in the event that JavaScript is disabled or not allowed on a browser. Please note: the `<noscript>` portion is not required, but is there in case you need an alternative to javascript.

The '.push()' method accepts a single parameter of type array, containing three items:

* The **first item** in the array is the **conversion_type** that Yieldmo will receive. This can read "sale", "transaction", "checkout", or any other keywork that suits your business needs.
> Note: Please ensure you communicate the conversion types you wish to track to your Yieldmo Account Manager for proper reporting. 
* The **second item** in the array is the **ymadvid**, which is your custom advertiser ID.
* The **third position** in the array is a simple object containing a key-value pair of additional metadata. You may add in price, size, color, name, e-mail address, etc., i.e. anything you'd like to track along with the conversion. We do not allow nesting other objects or arrays within this object.

For the `<noscript>` version, simply represent these items as query params as part of the `src` attribute of the `img` tag.
