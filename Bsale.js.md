<sub><sup>[[Archivos]] > Bsale.js</sup></sub>

# Bsale

Bsale es un objecto global.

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

### getCart()
Obtener el carro guardado en sessionStorage o desde la API
```js
Bsale.getCart(function callback(data) {
    // retorna un json con el carro
})
```
#### Parámetros
##### callback
Funcion que se va a ejecutar cuando se obtenga el carro desde la sesión o la API.

### getCart()
### addToCart()
### updateCart()
### removeFromCart()
### productClick()
### checkout()
### tagmanager()
### pixel()