url: `/cart/display/[nombre plantilla carro]`

## Variantes generales 

| Código             | Descripción | 
| ------------------ | ----------- |
| `{{subtotal}}`     | subtotal del carro (suma de todos los subtotales de los productos |
| `{{items}}`        | Cantidad de items |
| `{{url_checkout}}` | url del checkout Bsale |
| `{{url_home}}`     | url del home |

## items del carro
Corresponde al detalle del carro (arreglo).

Se utiliza "for". Ejemplo:
```css
{% for item in cart_d %}
     {{item.quantity}}
     {{item.value}}
     {{item.discount}}
     {{item.name}}
     {{item.subTotal}}
     {{item.id}}
     {{item.discountId}}
     {{item.image}}
     {{item.variantId}}
     {{item.sku}}
     {{item.link}}
     {{item.description}}
{% endfor %}
```

| Antiguo                           | Nuevo                | Descripción                       |
| --------------------------------- | -------------------- | --------------------------------- |
|`{{item.cd_q}}`                    |`{{item.quantity}}`   | Unidades de un producto del carro |
|`{{item.cd_unit_value}}`           |`{{item.value}}`      | Valor del Producto |
|`{{item.cd_discount}}`             |`{{item.discount}}`   | Descuento |
|`{{item.cd_item_name}}`            |`{{item.name}}`       | Nombre del producto (concatenación de nombre del producto con variant del producto) |
|`{{item.cd_sub_total}}`            |`{{item.subTotal}}`   | Subtotal del producto, calculo entre unidades y valor del producto |
|`{{item.cd_id}}`                   |`{{item.id}}`         | ID del producto dentro del carro |
|`{{item.cd_id_discount}}`          |`{{item.discountId}}` | ID del descuento |
|`{{item.cd_image}}`                |`{{item.image}}`      | Imagen del producto |
|`{{item.id_variante_producto}}`    |`{{item.variantId }}`  | ID de la variante|
|`{{item.codigo_variant_producto}}` |`{{item.sku}}`        | SKU |
|                                   |`{{item.link}}`       | url de la página del producto |
|                                   |`{{item.description}}`| Descripción del producto |


## URLS de api carro

### 1. TOTAL CARRO
```
/cart/get_total_cart
```

#### Respuesta sin datos
```js
{
   total: null,
   items: null,
   mgs: "text/html"
}
```

#### Respuesta con datos (productos en el carro)
```js
{
   total: "$ 1.000",
   items: 1,
   mgs: "text/html"
}
```
