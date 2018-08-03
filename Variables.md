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
* [[Lista de Variables]]