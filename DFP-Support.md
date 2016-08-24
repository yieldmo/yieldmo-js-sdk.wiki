**Yieldmo supports ad serving via DFP (Double-click for Publishers)**  

Yieldmo ad units will be served inside a DFP iFrame.

In order to allow full functionality of Yieldmo's interactive formats, **please ensure that SafeFrame is turned OFF and adhesion units are not being used**.

SafeFrame mode is currently not supported by Yieldmo, as our SDK needs full access to the parent publisher page.  

The placement tag that goes in the DFP creative will look the same as as a [sample placement code](Simple-page#sample-placement-code).

## Setting up 

1. Publisher to create and implement a DFP ad unit on the site if one is not already created and available for Yieldmo.

2. Publisher to create 1 line item order exclusively for the Yieldmo ad network -

   -  This can be set up as 100% Sponsorship or Network for dedicated backfill - please reach out to your account representative for this. 

   -  Target it to the appropriate ad unit.

3. For each order, implement our "placement tag" into the order creative field

## Sizing 

Yieldmo ads are fully responsive and don't need any specific sizing information to be fully functional. Please ensure that SafeFrame is off and adhesion units are not being used. In the event that you have to specify a size for targeting purposes, any size entry would work, as our units will resize. The most common sizes used by publishers are `300x250` and `300x50`.

If you would like to restrict ad sizes, please reach out to your Yieldmo representative. 

For more information or assistance pertaining to DFP, please contact our publisher operations team.  

_Yieldmo currently does not support DFP refresh, but we're working on it. Contact your account manager at Yieldmo for updates on the status of that feature._

## Click Macro (new)

Yieldmo tags now support DFP Click Macros. To pass through the DFP click macro to our placement, add the `data-dfp-macro` attribute to your placement tag, such that your final placement tag might look something like this:

```html
<div id="ym_1234567890" class="ym" data-dfp-macro="%%CLICK_URL_UNESC%%"></div>
<script type="text/javascript">
(function(e,t){if(t._ym===void 0)
{t._ym="";var m=e.createElement("script");m.type="text/javascript",
m.async=!0,m.src="//static.yieldmo.com/ym.min.js",
(e.getElementsByTagName("head")[0]||e.getElementsByTagName("body")[0]).appendChild(m)}
else t._ym instanceof String||void 0===t._ym.chkPls||t._ym.chkPls()})(document,window);
</script>

```

## Licensed Formats in DFP

Our publisher operations team will deliver the correct publisher tags to drop into your DFP creative. Kindly get in touch with your account manager at Yieldmo.