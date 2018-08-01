Bienvenido a la wiki de liquid para sitios bsale

#Estructuras Básicas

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

## Inserción de contenido con condiciones 

```

{% if contenido %}
   {{ contenido }}
{% end if %}

```

Sólo inserta el contenido si se cumple la condición lógica


