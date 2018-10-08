<sub><sup>[[Archivos]] > Bsale.js</sup></sub>

# Bsale

Bsale es un objecto global.

## Config

Bsale tiene como única propiedad de instancia un objecto de configuración, el cual puede ser modificado en el archivo [[ config.js ]].

```js
Bsale.config
```

## Bsale API

Métodos para comunicarse con la API de Bsale:
* [getCart()](#getcart)
* [[addToCart()]]
* [[updateCart()]]
* [[removeFromCart()]]
* [[productClick()]]
* [[checkout()]]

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

## Tracking
Enviar eventos personalizados a Google Tag Manager y Facebook Pixel:
* [[tagmanager()]]
* [[pixel()]]