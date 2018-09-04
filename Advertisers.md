# Advertisers

Yieldmo allows advertisers to track leads, intentions, and conversions. In order to do so, advertisers need only their [unique advertiser id](https://github.com/yieldmo/yieldmo-js-sdk/wiki/Yieldmo-Advertiser-SDK#getting-your-advertiser-id). There are two ways to integrate conversion tracking:

* Yieldmo Immediately-Invoked Function Expression(IIFE) Script (Basic Solution):  
Fire off a conversion tracking call by simply dropping your Yieldmo IIFE JavaScript tag into the head of the page. As soon as it is parsed by the browser, it will make a conversion call to Yieldmo's tracker.
* Yieldmo SDK "track" method (Advanced Solution):  
Load the Yieldmo Advertiser SDK into your site and invoke the public tracking method at any given time. This is a great solution for single-page applications (SPA) or applying logic before tracking a conversion.