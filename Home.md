Bienvenido a la wiki de liquid para sitios Bsale

# Estructuras Básicas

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

### Definir una nueva variable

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
## Filtros

Existen muchos filtros de liquid que te permite personalizar el resultado de la variable todos estos filtros se aplican con un slach o barra vertical `|` seguido del nombre del filtro.

```js
//nombre = Juan
{{ nombre | upcase }}
```
Resultado
```
JUAN
```

## Inserción de contenido con condiciones 

Las estructuras lógicas te permite agregar dinamismo a tu template condicionando cuando y cómo se dibujan las variables.

```js
//product.discount = 10
//dibuja el descuento sólo si es mayor a 0
{% if product.discount > 0 %}
   {{ product.discount }}
{% endif %}

```
Resultado
``` js
10
```
Puedes revisar todas las estructuras en [[Estructuras Lógicas | Estructuras-Lógicas ]] 


