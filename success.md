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

***