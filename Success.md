url: /checkout/success/[código validación (suceso)]

Corresponde a la compra completada.


## Variables Liquid 

***

## Checkout:
Corresponde al detalle de la venta.

Para el **número del documento tributario** se utiliza:
```

{{checkout.numberDocumentTax}}

```


Para el **tipo de retiro (en tienda o despacho)** se utiliza:
```

{{checkout.storePick}}

```


Para el **nombre de la persona que retira** se utiliza:
```

{{checkout.pickName}}

```


Para el **rut de la persona que retira** se utiliza:
```

{{checkout.pickCode}}

```


Para el **Id del checkout** se utiliza:
```

{{checkout.id}}

```


Para el **nombre del comprador** se utiliza:
```

{{checkout.name}}

```


Para el **apellido del comprador** se utiliza:
```

{{checkout.lastName}}

```


Para el **email del comprador** se utiliza:
```

{{checkout.email}}

```


Para el **teléfono del comprador** se utiliza:
```

{{checkout.phone}}

```


Para el **código zip del comprador** se utiliza:
```

{{checkout.clientCode}}

```


Para el **país del comprador** se utiliza:
```

{{checkout.country}}

```


Para el **estado del comprador** se utiliza:
```

{{checkout.state}}

```


Para la **ciudad del comprador** se utiliza:
```

{{checkout.city}}

```


Para la **dirección despacho del comprador** se utiliza:
```

{{checkout.street}}

```


Para la **comuna del comprador** se utiliza:
```

{{checkout.cityZone}}

```


Para el **número del domicilio de despacho** se utiliza:
```

{{checkout.number}}

```


Para el **código postal del despacho** se utiliza:
```

{{checkout.postcode}}

```


Para el **código del edificio** se utiliza:
```

{{checkout.buildingNum}}

```


Para el **costo del del despacho** se utiliza:
```

{{checkout.shippingCost}}

```


Para el **comentario agregado al despacho** se utiliza:
```

{{checkout.shippingComment}}

```


Para el **Nombre del medio de pago** se utiliza:
```

{{checkout.payType}}

```


Para el **Id del medio de pago** se utiliza:
```

{{checkout.payId}}

```


Para la **fecha de la compra** se utiliza:
```

{{checkout.createAt}}

```


Para el **valor total del carro la compra** se utiliza:
```

{{checkout.totalCart}}

```


Para el **valor total de la compra** se utiliza:
```

{{checkout.total}}

```


Para los **datos de facturación del usuario (en formato JSON)** se utiliza:
```

{{checkout.extrasUserData}}

```


Para el **Nombre del tipo de despacho** se utiliza:
```

{{checkout.shippingName}}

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


## Cart:
Corresponde al detalle del carro (arreglo). Se mantiene estructura de Cart_d.

Se utiliza "for". Ejemplo:
```

{% for item in cart%}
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


***

## Pay_detail:
Corresponde al detalle del sistema de pago.

Se utiliza:
```

(ESTO ESTÁ PENDIENTE)


```


***


## Url_home:
Corresponde a la url del inicio del sitio.

Se utiliza:
```

{{url_home}}


```


***