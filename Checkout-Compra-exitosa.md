url: `/checkout/success/[código validación {token}]`

Corresponde a la compra completada.


## Checkout:
Corresponde al detalle de la venta.

| variable | dato |
| -------- | ---- |
|`{{checkout.numberDocumentTax}}` | numero de documento tributario |
|`{{checkout.storePick}}`| tipo de retiro (en tienda o despacho)|
|`{{checkout.id}}`| ID checkout |
| **Comprador**| |
|`{{checkout.name}}`| Nombre Comprador |
|`{{checkout.lastName}}`| Apellido Comprador|
|`{{checkout.email}}`| Email Comprador  |
|`{{checkout.phone}}`| Teléfono Comprador|
|`{{checkout.clientCode}}`| *zip code *|
|**Despacho** ||
|`{{checkout.shippingName}}`|Nombre tipo de Despacho|
|`{{checkout.country}}`| Pais |
|`{{checkout.state}}`| Estado / Region |
|`{{checkout.city}}`| Ciudad |
|`{{checkout.street}}`| Calle |
|`{{checkout.number}}`| Numero de la dirección |
|`{{checkout.cityZone}}`| Comuna / Distrito|
|`{{checkout.postcode}}` | Código postal | 
|`{{checkout.buildingNum}}`|Numero del edificio |
|`{{checkout.shippingComment}}`| Comentario o indicación del Cliente |
| **Retiro**| |
|`{{checkout.pickName}}`| nombre de la persona que retira|
|`{{checkout.pickCode}}`| rut de la persona que retira |
| **Medio de pago** ||
|`{{checkout.payId}}`|ID |
|`{{checkout.payType}}` | nombre |
|`{{checkout.createAt}}`| Fecha de Compra |
| `{{checkout.createAtZone}}`| `new` Fecha de Compra con zona horario del país | 
|`{{checkout.totalCart}}`| Total de Compra|
|`{{checkout.shippingCost}}`|Costo del Despacho|
|`{{checkout.total}}`| Valor total de compra carro + despacho |
| **Compra**| |
|`{{cart}}`| `object` [detalle de carro](#detalle-de-tarro) |

## Detalle de carro:
mantiene estructura de `cart_d`.

```js

{% for item in cart %}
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

| variable | valor | 
| -------- | ----- |
|`{{item.quantity}}`||
|`{{item.value}}`||
|`{{item.discount}}`||
|`{{item.name}}`||
|`{{item.subTotal}}`||
|`{{item.id}}`||
|`{{item.discountId}}`||
|`{{item.image}}`||
|`{{item.variantId}}`||
|`{{item.sku}}`||
|`{{item.link}}`||
|`{{item.description}}`||











Para los **datos de facturación del usuario (en formato JSON)** se utiliza:
```

{{checkout.extrasUserData}}

```





Para definir si **es depacho por cobrar** se utiliza:
```

{{checkout.shippingReceivable}}

```


Para el **id del medio de pago** se utiliza:
```

{{checkout.pay.id}}

```


Para el **nombre del medio de pago** se utiliza:
```

{{checkout.pay.name}}

```


Para la **imagen del medio de pago** se utiliza:
```

{{checkout.pay.image}}

```


Para los **datos comunes hash** se utiliza:
```

{{checkout.pay.commonData}}

```

***

Para el **número del documento tributario** se utiliza:
```

{{item.num_doc_tributario}}

```


Para definir si **retira en tienda o es despacho** se utiliza:
```

{{item.co_store_pick}}

```


Para el **nombre de la persona que retira** se utiliza:
```

{{item.co_pick_name}}

```


Para el **rut de la persona que retira** se utiliza:
```

{{item.co_pick_code}}

```


Para los **datos de facturación del usuario (en formato JSON)** se utiliza:
```

{{item.co_extras_user_data}}

```


Para el **nombre del comprador** se utiliza:
```

{{checkout.co_name}}

```


Para el **apellido del comprador** se utiliza:
```

{{checkout.co_last_name}}

```


Para el **teléfono del comprador** se utiliza:
```

{{checkout.co_phone}}

```


Para el **país del comprador** se utiliza:
```

{{checkout.co_country}}

```


Para el **estado del comprador** se utiliza:
```

{{checkout.co_state}}

```


Para la **ciudad del comprador** se utiliza:
```

{{checkout.co_city}}

```


Para la **dirección despacho del comprador** se utiliza:
```

{{checkout.co_street}}

```


Para el **número del domicilio de despacho** se utiliza:
```

{{checkout.co_number}}

```


Para el **código postal del despacho** se utiliza:
```

{{checkout.co_postcode}}

```


Para el **código del edificio** se utiliza:
```

{{checkout.co_building_num}}

```


Para el **costo del del despacho** se utiliza:
```

{{checkout.co_shipping_cost}}

```


Para el **comentario agregado al despacho** se utiliza:
```

{{checkout.co_shipping_comment}}

```


Para la **fecha de la compra** se utiliza:
```

{{checkout.co_created_at}}

```


Para el **valor total de la compra** se utiliza:
```

{{checkout.co_total_cart}}

```


Para la **información del medio de pago** se utiliza:
```

{{checkout.pay}}

```


***









***

## Pay_detail:
Corresponde al detalle del sistema de pago.

Se utiliza:
```

(ESTO ESTÁ PENDIENTE)


```


***




***