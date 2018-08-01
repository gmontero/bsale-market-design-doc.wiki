Bienvenido a la wiki de liquid para sitios Bsale

# Estructuras Básicas

## Inserción de variables
```js
//title = hola mundo
{{ title }}

```
Resultado
```js
hola mundo
```
Inserta el texto siempre que este exista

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

## Inserción de contenido con condiciones 

Las estructuras lógicas te permite agregar dinamismo a tu template condicionando cuando y cómo se dibujan las variables.
Puedes revisar todas las estructuras en [[Estructuras Lógicas | Estructuras-Lógicas ]] 


