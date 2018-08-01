Dentro de liquid puedes emplear estructuras lógicas para dar dinamismo a tu template. 
Para los siguientes ejemplo vamos a considerar 
```js
product.discountRate = 60
```

### Secuencia lógica IF

Imprime el dato sólo si se cumple la condición dentro del **IF**

```js
//dibujar del descuento sólo si es mayor a 0
{% if product.discountRate > 0 %}
   {{ product.discountRate }}
{% endif %}
```
Resultado
```js
60
```

### Secuencia lógica UNLESS

Al contrarío de **IF**, **UNLESS** dibuja el dato si la respuesta a falsa (si no se cumple la condición)
```js
//dibuja el descuento si no es menor a 0
{% unless product.discountRate < 0 %}
   {{ product.discountRate }}
{% endunless %}
```
Resultado
```js
60
```
### ELSE
Permite definir una alternativa si no se cumple la condición dentro del **IF** o **UNLESS**

```js
//dibujar del descuento sólo si es mayor a 60, sino escribe _"no hay descuento"_
{% if product.discountRate > 60 %}
   {{ product.discountRate }}
{% else %}
   No hay descuento
{% endif %}
```
Resultado
```js
No hay descuento
```
```js
//dibujar del descuento sólo si no es menor a 0, sino escribe _"no hay descuento"_
{% unless product.discountRate < 0 %}
   {{ product.discountRate }}
{% else %}
   No hay descuento
{% endunless %}
```

Resultado
```js
60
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
Resultado
Resultado
```js
Super Descuento 60
```