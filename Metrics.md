<sub><sup>[[JS Bsale]] > Metrics</sup></sub>

# Metrics

Metrics es un objecto global presente en todos los nuevos templates. Tiene como propósito ser un intermediario en la comunicación con la API de Bsale y herramientas de tracking y brinda información acerca del sitio.

## Métodos

Eventos por defecto:
* [[addToCart() | addToCart]]
* [[removeFromCart() | removeFromCart]]
* [[viewProduct() | viewProduct]]
* [[search() | search2]]
* [[formSent() | formSent]]
* [[checkout() | checkout]]
* [[purchase() | purchase]]

Eventos personalizados:
* [[customEvent() | customEvent]]

## Sobreescribir eventos por defecto

Es posible sobreescribir los métodos que están por defecto en el objecto Metrics. Para ello es necesario redefinirlo de la siguiente manera:

```js
Metrics.addToCart = function (cartItem) {
  return {
    // método custom
  }
}
```
 