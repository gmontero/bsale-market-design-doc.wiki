<sub><sup>[[Home]] > [[Liquid Bsale]] > [[Filtros | Filtros Bsale Liquid]] > Filtros Matemáticos</sup></sub>

Son aplicables siempre que la variable retorne un número, por ejemplo:
```js
{{ product.final_price}} 
```
##### Resultado
```js
10000
```

### 1. Suma
```js
// product.final_price = 10000
{{ product.final_price | plus: 500}} 

```
##### Resultado
```js
//(10000 + 500)=
10500
```

### 2. Resta
```js
// product.final_price = 10000
{{ product.final_price | minus: 500}}

```
##### Resultado
```js
//(10000 - 500)= 
9500
```

### 3. Multiplicación
```js
//product.final_price = 10000
{{ product.final_price | times: 2}} 

```
##### Resultado
```js
//(10000 * 2)=
20000
```

### 4. División
```js
//product.final_price = 10000
{{ product.final_price | divided_by: 2}}

```
##### Resultado
```js
//(10000 / 2)=
5000
```

### 5. Combinación de operaciones
```js
//product.final_price = 10000
{{ product.final_price | divided_by: 2 | plus: 500}}

```
##### Resultado
```js
//(10000 / 2) + 500 =
5500
```
### 6. Combinación de variables
En las operaciones puedes llamar a otras variables 
```js
//product.final_price = 10000
{{ product.final_price | plus: product.final_price}}

```
##### Resultado
```js
//(10000 + 10000) =
20000
```

### 7. Combinación de variables y operaciones
En las operaciones puedes llamar a otras variables 
```js
//product.final_price = 10000
{{ product.final_price | plus: product.final_price | minus: 500}}

```
##### Resultado
```js
//(10000 + 10000) - 500 =
19500
```