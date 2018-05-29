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

***