<sup>[[JS Bsale]] > [[Metrics]] > addToCart</sup>

# addToCart

Metrics es un objecto global presente en todos los nuevos templates. Tiene como propósito almacenar la interacción de los usuarios, enviando los distintos eventos a Google Tagmanager, Google Analytics y/o Facebook Pixel, si están integrandos. Actualmente, existen un total de 7 eventos que siempre se trackan por defecto, los cuales pueden ser modificados, y, además, ofrece una interfaz para enviar eventos personalizados.

## Métodos

Eventos por defecto:
* [[addToCart() | Metrics.addToCart]]
* [[removeFromCart() | Metrics.removeFromCart]]
* [[viewProduct() | Metrics.viewProduct]]
* [[search() | Metrics.search]]
* [[formSent() | Metrics.formSent]]
* [[checkout() | Metrics.checkout]]
* [[purchase() | Metrics.purchase]]

Eventos personalizados:
* [[customEvent() | Metrics.customEvent]]

## Sobreescritura

Para sobreescribir el método y personalizar la información que se envía, se debe redefinir en el objecto [[Metrics]]. La función va a rebicir como único argumento el ítem que fue agregado al carro, el cual es una instancia de [[CartItem]].

```js
Metrics.addToCart = function (cartItem) {
  return {
    gtm: {
      event: null,
      data: null
    },
    analytics: {
      event: null,
      data: null
    },
    pixel: {
      event: null,
      data: null
    }
  }
}
```
 