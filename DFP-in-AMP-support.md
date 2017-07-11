Yieldmo supports serving on AMP through DFP with a few things to note:


1. Only formats compatible with AMP are allowed. Speak with your Yieldmo representative for more information.


2. Multi-sized ads work on DFP in AMP with the usual limitations individually imposed by the AMP environment and the DFP environment.


3. There is a difference between serving Yieldmo on AMP, and serving Yieldmo on AMP through DFP. In the latter case, DFP renders the Yieldmo tag, so publishers need to use a DFP tag. 


--------------------------------
### Changes to the tag:


The tag that publishers will have to use is similar to our regular AMP tags but not exactly the same.


Our regular Yieldmo AMP tag looks like this:

[[img/no.png]]


The  DFP-in-AMP tag looks like this :

[[img/yes.png]]


Here is how each parameter in a DFP tag is different:

* The width and height on the tag must match exactly the width and height of the ad, as configured in DFP. 
* The ```type``` parameter must be ```‘doubleclick’```
* There is no data-ymid parameter, instead we must include a ```data-slot``` parameter
* The ```data-slot``` parameter must include the DFP Ad Unit ID, for example ```‘/5555555/Ad_Name’```. For information on how to obtain the Ad Unit ID, see below. This is the only thing that will vary for each publisher, and each publisher will need to do this themselves. 
* The ```json``` parameter must have the value ```‘{“useSameDomainRenderingUntilDeprecated”:1}’``` - this comes from here - https://github.com/ampproject/amphtml/blob/master/ads/google/doubleclick.md#temporary-use-of-usesamedomainrenderinguntildeprecated


For more information on how AMP supports DFP ads, see the AMP documentation page [here](https://github.com/ampproject/amphtml/blob/master/ads/google/doubleclick.md).


------------------------------------
### How to get the Ad Unit ID for Yieldmo DFP ads: 


1. First set up one of our placements in DFP. See documentation [here](https://github.com/yieldmo/yieldmo-js-sdk/wiki/DFP-support).  Paste our regular Yieldmo code-on-page tags in the Creative window under **‘Settings’ > ‘Codesnippet.’**

 [[img/creative.png]]

2. Once the Yieldmo placement is properly set up in DFP, go to the Ad Unit page. It will look something like this:

 [[img/adunits.png]]

3. Click on the Generate Tags button.
4. Select ‘mobile applications,’ then click ‘continue.’

 [[img/1.png]]

5. In ‘select tag options’ click ‘continue.’

 [[img/2.png]]

6. The ‘tag results’ step shows your Ad Unit ID. 

 [[img/3.png]]

The Ad Unit ID is what the publisher will paste in the ```data-slot``` part of the AMP tag like so:

```html
<amp-ad width=300 height=250
	type=”doubleclick”
	data-slot=”<publisher’s Ad Unit ID here>” 
	json= ‘{“useSameDomainRenderingUntilDeprecated”’:1}’>
</amp-ad>
```

This is the tag that will go on the publisher's page.







