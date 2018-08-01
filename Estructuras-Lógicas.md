Dentro de liquid puedes emplear estructuras lógicas para dar dinamismo a tu template. 

### Definir una nueva variable

Definir una nueva variable con valor x y llamarla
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
### Secuencia lógica IF

Imprime el dato sólo si se cumple la condición dentro del **IF**

```js
//dibujar del descuento sólo si es mayor a 0
{% if product.discountRate > 0 %}
   {{ product.discountRate }}
{% endif %}
```

### Secuencia lógica UNLESS

Al contrarío de **IF**, **UNLESS** dibuja el dato si la respuesta a falsa (si no se cumple la condición)
```js
//dibuja el descuento si no es menor a 0
{% unless product.discountRate < 0 %}
   {{ product.discountRate }}
{% endunless %}
```

### ELSE
Permite definir una alternativa si no se cumple la condición dentro del **IF** o **UNLESS**

```js
//dibujar del descuento sólo si es mayor a 0, sino escribe _"no hay descuento"_
{% if product.discountRate > 0 %}
   {{ product.discountRate }}
{% else %}
   No hay descuento
{% endif %}
```

```js
//dibujar del descuento sólo si no es menor a 0, sino escribe _"no hay descuento"_
{% unless product.discountRate < 0 %}
   {{ product.discountRate }}
{% else %}
   No hay descuento
{% endunless %}
```

### ELSIF compuestos, IF compuestos
```js
// dibujar del descuento si es mayor a 0, 
// si es mayor a 50 escribe super descuento
// de lo contrario escribe _"no hay descuento"_
{% if product.discountRate > 0 %}
   {{ product.discountRate }}
{% elsif product.discountRate > 50 %}
   Super Descuento {{ product.discountRate }}
{% else %}
   No hay descuento
{% endif %}
```
