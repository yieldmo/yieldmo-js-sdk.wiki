# Integrating Yieldmo Ads

If you have a login to [Yieldmo's Admin portal](https://admin.yieldmo.com) already set up, you may use Yieldmo's admin tool to generate the code on a per-placement, per-site basis. Alternatively, a representative from Yieldmo may personally deliver your code to you via e-mail.

The placement code is designed to request the remote SDK library only once, even if there are multiple placements on the same page.

## Sample Placement Code

```html
<!-- The value of the id attribute should be your placement ID, provided to you by our operations team or fetched from the admin portal -->
<div id="ym_1234567890" class="ym"></div>
<script type="text/javascript">
(function(e,t){if(t._ym===void 0)
{t._ym="";var m=e.createElement("script");m.type="text/javascript",
m.async=!0,m.src="//static.yieldmo.com/ym.min.js",
(e.getElementsByTagName("head")[0]||e.getElementsByTagName("body")[0]).appendChild(m)}
else t._ym instanceof String||void 0===t._ym.chkPls||t._ym.chkPls()})(document,window);
</script>

```

* [Example page](http://test.yieldmo.com/example_pages/publisher/normal_placement.html)

## Notes:

* An engineer will need to add the code into the DOM container that we're expected to appear in. In the spirit of maintaining W3C standards and not creating duplicate elements with the same id attribute, this unique placement is to not be repeated on the same page. Doing so will result in the second duplicated placement never displaying an ad.
* Yieldmo ad placements are meant to be used once per hard page refresh.