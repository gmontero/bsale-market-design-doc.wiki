# Compra Realizada

| variable | significado | 
| -------- | ----------- |
|`{{site.logo}}`| logo de la empresa | 
|`{{site.name}}`| nombre de la empresa | 
|`{{orderDetail.numberDocumentTax}}`| Número de documento |
|`{{orderDetail.createAtZone}}`|Fecha Pedido _**aplicar [[Filtros de Fecha]]**_|
|`{{orderDetail.storePick}}`| `0` Despacho <br/> `1` Retiro en Tienda  |


## Información del Cliente (Comprador)
| variable | significado | 
| -------- | ----------- |
|`{{orderDetail.name}}`|Nombre|
|`{{orderDetail.lastName}}`| Apellido|
|`{{orderDetail.email}}`|Email|
|`{{orderDetail.phone}}`| Teléfono |



## Forma de Entrega 

Si la variable `{{orderDetail.co_store_pick}}` es de valor: 
* `0` la forma de entrega es despacho
* `1` la compra es un retiro en tienda

### Despacho 
| variable | significado |
|---------|------------|
|`{{orderDetail.postcode}}`|Código Postal |
|`{{orderDetail.country}}`| País |
|`{{orderDetail.state}}`| Estado o Región |
|`{{orderDetail.city}}`| Ciudad |
|`{{orderDetail.street}}`| Calle |
|`{{orderDetail.cityZone}}`|     |
|`{{orderDetail.number}}`| Número de Calle |
|`{{orderDetail.buildingNum}}`| Número de Departamente / Oficina |
|`{{orderDetail.shippingComment`| Comentario de Despacho |

### Retiro en tienda
| variable | significado |
|----------|-------------|
|`{{orderDetail.shippingReceivable}}`|`boolean`|
|`{{orderDetail.shippingName}}`| Nombre sistema de Despacho |
|`{{orderDetail.pickName }}`|Persona que recibe o retira |
|`{{orderDetail.pickCode }}`|RUT o DNI de quien recibe o retira|

## Forma de Pago
| variable | significado |
|----------|-------------|
|`{{orderDetail.pt_name}}`|Nombre Forma de Pago|
|`{{orderDetail.pt_id}}`|Tipo de entrega si es `2` es Transferencia Bancaria |
| **Transferencia Bancaria**||
|`{{orderDetail.pay.commonData.ACCOUNT_NAME}}`|Titular|
|`{{orderDetail.pay.commonData.PAY_BANK_RUT}}`|RUT|
|`{{orderDetail.pay.commonData.PAY_BANK_TYPE}}`|Tipo de Cuenta|
|`{{orderDetail.pay.commonData.PAY_BANK_NAME}}`|Nombre de Banco|
|`{{orderDetail.pay.commonData.PAY_BANK_ACCOUNT}}`|N° de Cuenta|
|`{{orderDetail.pay.commonData.PAY_BANK_EMAIL}}`|Email cuenta|

## Detalle de la compra
| variable | significado |
|----------|-------------|
|`{{cartDetail}}`|`object `Detalle de productos comprados|
|`{{orderDetail.co_total_cart}}`| Total de los Productos |
|`{{orderDetail.co_shipping_cost}}`| Costo de Despacho |
|`{{orderDetail.discountCost}}`| Total de Descuentos |
|`{{orderDetail.total}}`| Total de la Compra ( Total de Productos + Despacho - Descuentos)|

### Detalle de productos comprados
```js
{% for item in cartDetail %}
   {{item.cd_item_name}}
   {{item.cd_image}}
   {{item.cd_q}}
   {{item.cd_unit_value}}
   {{item.cd_discount}}
   {{item.cd_sub_total}}
{% endfor %}
```

| variable | significado |
|----------|-------------|
|`{{item.cd_item_name}}`| Nombre del producto |
|`{{item.cd_image}}`| Imagen del producto |
|`{{item.cd_q}}`| Cantidad Comprada |
|`{{item.cd_unit_value}}`| Precio unitario sin Descuento |
|`{{item.cd_discount}}`| Descuento del producto |
|`{{item.cd_sub_total}}`| Precio Final (precio unitario x cantidad - descuento)|


