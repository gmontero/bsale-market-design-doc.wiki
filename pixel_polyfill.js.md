<sub><sup>[[Archivos]] > Bsale.js</sup></sub>

# Facebook Pixel "polyfill"

This small library does it possible to send events to Facebook Pixel in any template. The events it tracks are an entry to a product, when a product is added to the cart and when the purchase is finished. However, due to the lack of standardization between the templates, it's really difficult to get information about these events, which might change in the future, when the whole platform would be rebuilt.

```js
(function () {

    function track(event, data) {
        if (typeof fbq !== 'undefined') {
            fbq('track', event, data)
            console.log('Pixel polyfill:', {event: event, data: data})
        }
    }

    $('body').on('click', 'a, button, input[type="submit"]', function () {
        if ($(this).is('a') && $(this).attr('href') && $(this).attr('href').indexOf('product') !== -1) {
            // to do: get products info
            track('ViewContent', {})
        }
        else if (($(this).is('button') || $(this).is('input[type="submit"]')) && /add|to|cart|char/.test($(this).attr('onclick'))) {
            // to do: get products info
            track('AddToCart', {})
        }
        return true
    })

    $(window).on('load', function () {
        if (location.pathname.indexOf('checkout/success') !== -1) {
            // to do: get purchase info
            track('Purchase', {})
        }
    })
})()
```