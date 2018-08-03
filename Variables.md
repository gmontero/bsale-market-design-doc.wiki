<sub><sup>[[Home]] > [[Liquid Bsale]] > Variables </sup></sub>

* [Inserción de Variables](Variables#inserción-de-variables)
* [Definir una nueva Variable](Variables#definir-una-nueva-Variable)
* [Capturar una nueva Variable](Variables#capturar-una-nueva-variable)
* [Tipos de variables en Bsale](Variables#tipos-de-variables-en-bsale)


## Inserción de variables
```js
//title = hola mundo
{{ title }}

```
Resultado
```js
//Inserta el texto siempre que este exista
hola mundo
```

## Definir una nueva variable

También puedes definir una nueva variable con valor **x** y llamarla

```js
// definir una variable de valor 10
{% assign nueva_variable = 10 %}
// llamar a esa variable
{{nueva_variable}}
```
Resultado
```js
10
```

## Capturar una nueva variable

Otra forma de definir una variable es empleando `{% capture %}`, a deferencia de `{% assign %}`, **capture** se puede difinir estructuras complejas empleado [[Estructuras Lógicas]]

```js
// definir una nueva_variable, si el descuento del producto es mayor a 50
{% capture nueva_variable %}
   {% if product.discount > 50 %}
      Es muy barato!!!
   {% endif %}
{% endcapture %}
```
Si el descuento es mayor a 50
```js
// nueva_variable = "Es muy barato !!!"
{{ nueva_variable }}
```
Resultado
```js
Es muy barato
```

Si el descuento es menor a 50
```js
// nueva_variable = ""
{{ nueva_variable }}
```
Resultado
```js

```

## Tipos de variables en Bsale
* [[Sitio]]
* [[Productos | Variables para Productos]]
* [[Colecciones]]
* [[Articulo]]
* [[Carro]]
* [[Formulario]]