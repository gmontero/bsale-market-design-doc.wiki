<sub><sup>[[Archivos]] > Bsale.js</sup></sub>

# Bsale

Bsale es un objecto global presente en todos los nuevos templates. Tiene como propósito ser un intermediario en la comunicación con la API de Bsale y herramientas de tracking y brinda información acerca del sitio.

## Propiedades

Bsale tiene como única propiedad de instancia un objecto de configuración, el cual puede ser modificado en el archivo [[ config.js ]].

```js
Bsale.config
```

## Métodos

Para comunicarse con la API de Bsale:
* [getCart()](#getcart)
* [addToCart()](#addtocart)
* [updateCart()](#updatecart)
* [removeFromCart()](#removefromcart)
* [productClick()](#productclick)
* [checkout()](#checkout)

Para enviar eventos personalizados a Google Tag Manager y Facebook Pixel:
* [tagmanager()](#tagmanager)
* [pixel()](#pixel)

Helpers:
* [store()](#store)
* [createElement()](#createElement)

### getCart()
Obtener el carro si fue almacenado en sessionStorage o desde la API
#### Parámetros
##### callback
Función que se va a ejecutar cuando se obtenga el carro desde la sesión o la API. Como único argumento recibe un objecto con el carro.
```js
Bsale.getCart(function (data) {
    // data es un json con el carro
    // el cual tiene la siguiente estructura: {total: 0, items: 0, mgs: "*/*  "}
})
```

### addToCart()
### updateCart()
### removeFromCart()
### productClick()
### checkout()
### tagmanager()
### pixel()
### store()
### createElement()