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