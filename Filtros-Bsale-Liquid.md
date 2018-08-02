<sub><sup>[[Home]] > [[Liquid Bsale]] > Filtros</sup></sub>

## Matemáticos
Son aplicables siempre que la variable retorne un número, por ejemplo:
```js
{{ product.final_price}} 
```
##### Resultado
```js
10000
```

### Suma
```js
// product.final_price = 10000
{{ product.final_price | plus: 500}} 

```
##### Resultado
```js
//(10000 + 500)=
10500
```

### Resta
```js
// product.final_price = 10000
{{ product.final_price | minus: 500}}

```
##### Resultado
```js
//(10000 - 500)= 
9500
```

### Multiplicación
```js
//product.final_price = 10000
{{ product.final_price | times: 2}} 

```
##### Resultado
```js
//(10000 * 2)=
20000
```

### División
```js
//product.final_price = 10000
{{ product.final_price | divided_by: 2}}

```
##### Resultado
```js
//(10000 / 2)=
5000
```

### Combinación de operaciones
```js
//product.final_price = 10000
{{ product.final_price | divided_by: 2 | plus: 500}}

```
##### Resultado
```js
//(10000 / 2) + 500 =
5500
```
