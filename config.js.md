<sub><sup>[[Archivos]] > config.js</sup></sub>

# Bsale.config

Config es una propiedad de instancia del objecto Bsale. Este devuelve información relevante al sitio y a las distintas vistas y puedeser modificado en el archivo [[ config.js ]].

## Propiedades

* [site](#site)
* [product](#product)
* [cart](#cart)

### site
Objecto con la configuración general del sitio.
#### Propiedades
##### country
String con el país de la tienda.
##### lang
String con el idioma de la tienda.
##### currency
String con el símbolo de la moneda de la tienda.
##### nav
Object con la configuración de la barra de navegación.
##### css
Array con las librerías que se cargarán una vez todo el sitiohaya cargado.
```js
Bsale.config.site.country  // => 'Chile'
Bsale.config.site.lang     // => 'es-CL'
Bsale.config.site.currency // => '$ '
Bsale.config.site.nav      // => { fixed: true }
Bsale.config.site.css      // => [/* librerías */]
```

### product
Objecto con la configuración de la vista de producto.
#### Propiedades
##### stock
Object con los mensajes que se muestran .
##### slider
Object con la configuración de todos los slider.
```js
Bsale.config.site.country  // => 'Chile'
Bsale.config.site.lang     // => 'es-CL'
Bsale.config.site.currency // => '$ '
Bsale.config.site.nav      // => { fixed: true }
Bsale.config.site.css      // => [/* librerías */]
```

### cart
Objecto con la configuración del carro.
#### Propiedades
##### dropdown
Boolean que determina si el carro se muestra además como dropdown o no.
```js
Bsale.config.cart.dropdown // => false
```