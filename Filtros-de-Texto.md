<sub><sup>[[Home]] > [[Liquid Bsale]] > [[Filtros | Filtros Bsale Liquid]] > Filtros de Texto</sup></sub>

* [Letra Capital](#Letra-Capital)
* [Minúsculas](#Minúsculas)
* [Mayúsculas](#Mayúsculas)
* [Tamaño del String](#Tamaño-del-String)
* [Adjuntar](#adjuntar)

## Letra Capital 
```js
//title = productos
{{ title | capitalize }}
```
Resultado
```js
"Productos"
```

## Minúsculas 
```js
//title = PRODUCTOS
{{ title | downcase }}
```
Resultado
```js
"productos"
```
## Mayúsculas  
```js
//title = productos
{{ title | upcase }}
```
Resultado
```js
"PRODUCTOS"
```
### Tamaño del String
Devuelve el numero de letras de una palabra
```js
//title = productos
{{ title | size }}
```
Resultado
```js
9
```
## Adjuntar 
Agrega caracteres a una cadena.
```js
//title = productos
{{ title | append: '.jpg' }}
```
Resultado
```js
"productos.jpg"
```


