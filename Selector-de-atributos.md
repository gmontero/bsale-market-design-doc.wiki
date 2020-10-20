Los selectores de atributos te permite filtrar la variante de un producto mediante los diferentes atributos que tiene una variante


## Ejemplo Producto camisa 

| variable | atributo color | atributo talla |
|----------| -------------- |----------------|
| Rojo S | Rojo | S | 
| Rojo M | Rojo | M | 
| Azul M | Azul | M |
| Azul L | Azul | L |
| Verde S | Verde | S |

### Combinaciones 

| | S | M | L |
|---|---|---|---|
|Azul|❌ |✔ |✔ |
| Rojo |✔ |✔ | ❌| 
| Verde |✔ |❌ |❌|

✔ = variable disponible

❌= variable NO disponible

Si el usuario selecciona un atributo, el resto de los atributos son filtrados segun esa selección de esta forma si selecciona `Azul`, como no existe la combinación Azul S, esta se mostrará como <ins>no disponible<ins>

| Atributo Color | Atributo Talla |
| -------------- | ---------------|
| ⚫ Azul <br> ⚪ Rojo <br> ⚪ Verde <br> | ⚪ S (no disponible) <br>⚪ M <br>⚪ L <br> |

Si el cliente hace clic en un <ins>atributo que este marcado como no disponible</ins> se har'a un reset del resto de los selectores y se agregará el texto no disponibles a los atributos que no se puedan combinar con el atributo seleccionado. 

| Atributo Color | Atributo Talla |
| -------------- | ---------------|
| ⚪ Azul (no disponible) <br> ⚪ Rojo  <br> ⚪ Verde  <br> | ⚫ S  <br> ⚪ M <br> ⚪ L |

Finalmente cuando cuando se seleccione una combinaciones disponible, se evaluará el stock de esta variante, en este caso `Rojo S` y se permitirá agregar al carro o encargar el producto si el stock fuese negativo. 

| Atributo Color | Atributo Talla |
| -------------- | ---------------|
| ⚪ Azul <br> ⚫ Rojo  <br> ⚪ Verde  <br> | ⚫ S  <br> ⚪ M <br> ⚪ L |

## Mensajes de error

Si al seleccionar los atributos, la combinación de estos no existe como variante se desplegara el mensaje 

> **_Opción "Atributo 1 Atributo2" No Disponible._**
>
> _Por favor seleccione otros atributos del producto_

Cuando este mensaje este desplegado se podrá ver el detalle del error en la consola del navegador. 

* **Razón 1:** No existen variantes con dichos atributos, por tanto no se puede agregar al carro
* **Razón 2:** Existe más de una variante con dichos atributos y por tanto no se puede definir cual agregar al carro. 

## Componente

Puedes revisar la ultima versión del componente acá 

[Componente Producto > Detalle > Atributos](https://github.com/gmontero/bsale-market-design-doc/wiki/Componente-Producto---detalle---atributos)