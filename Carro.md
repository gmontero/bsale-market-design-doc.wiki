url: /cart/display/[nombre plantilla carro]

Corresponde al conjunto de productos que se quieren comprar.

## Cart_d:
Corresponde al detalle del carro (arreglo).

Se utiliza "for". Ejemplo:
```

{% for item in cart_d%}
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
{% endfor%}

```

| Antiguo | Nuevo | Descripción |
| ------- | ----- | ----------- |
|`{{ item.cd_q }}`                    |`{{ item.quantity }}`   | Unidades de un producto del carro |
|`{{ item.cd_unit_value }}`           |`{{ item.value }}`      | Valor del Producto |
|`{{ item.cd_discount }}`             |`{{ item.discount }}`   | Descuento |
|`{{ item.cd_item_name }}`            |`{{ item.name }}`       | Nombre del producto |
|`{{ item.cd_sub_total }}`            |`{{ item.subTotal }}`   | Subtotal del producto, calculo entre unidades y valor del producto |
|`{{ item.cd_id }}`                   |`{{ item.id }}`         | ID del producto dentro del carro |
|`{{ item.cd_id_discount }}`          |`{{ item.discountId }}` | ID del descuento |
|`{{ item.cd_image }}`                |`{{ item.image }}`      | Imagen del producto |
|`{{ item.id_variante_producto }}`    |`{{ item.variantId }}`  | ID de la variante|
|`{{ item.codigo_variant_producto }}` |`{{ item.sku }}`        | SKU |
|                                     |`{{ item.link }}`       | url de la página del producto |
|                                     |`{{ item.description }}`| Descripción del producto |

Donde:
* {{item.quantity}}: Corresponde a la **cantidad de elementos** dentro del carro.
* {{item.value}}: Corresponde al **valor unitario del elemento**.
* {{item.discount}}: Corresponde **al descuento del elemento**.
* {{item.name}}: Corresponde al **nombre del elemento**.
* {{item.subTotal}}: Corresponde al **valor total del elemento**.
* {{item.id}}: Corresponde al **id del elemento** en el carro.
* {{item.discountId}}: Corresponde al **id del descuento**.
* {{item.image}}: Corresponde a la **url de la imagen** del elemento.
* {{item.variantId}}: Corresponde al **id de la variante** del elemento.
* {{item.sku}} Corresponde al **sku** del elemento. 
* {{item.link}} Corresponde **link del producto**.
* {{item.description}} Corresponde a la **descripción del producto**. 

***

## Url_home:
Corresponde a la url del inicio del sitio.

Se utiliza:

```

{{url_home}}

```

***

## Subtotal:
Corresponde al valor total del carro.

Se utiliza:

```

{{subtotal}}

```

***

## Items:
Corresponde al total de ítems que existen en el carro.

Se utiliza:

```

{{items}}

```

***

## Url_checkout:
Corresponde a la url de la compra.

Se utiliza:

```

{{url_checkout}}

```

***