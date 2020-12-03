# Compra Realizada

| variable | significado | 
| -------- | ----------- |
|`{{site.logo}}`| logo de la empresa | 
|`{{store}}`| nombre de la empresa | 
|`{{checkout.num_doc_tributario}}`| Número de documento |
|`{{checkout.co_created_at}}`|Fecha Pedido _**aplicar [[Filtros de Fecha]]**_|
|`{{checkout.co_store_pick}}`| `0` Despacho <br/> `1` Retiro en Tienda  |


## Información del Cliente (Comprador)
| variable | significado | 
| -------- | ----------- |
|`{{checkout.co_name}}`|Nombre|
|`{{checkout.co_last_name}}`| Apellido|
|`{{checkout.co_email}}`|Email|
|`{{checkout.co_phone}}`|Teléfono|

## Forma de Entrega 

Si la variable `{{checkout.co_store_pick}}` es de valor: 
* `0` la forma de entrega es despacho
* `1` la compra es un retiro en tienda

### Despacho 
| variable | significado |
|----------|-------------|
|`{{checkout.co_street}}`|Calle|
|`{{checkout.co_building_num}}`| Departamento u Oficina|
|`{{checkout.co_city_zone}}`||
|`{{checkout.co_shipping_comment}}`| Comentario del cliente |

### Retiro en tienda
| variable | significado |
|----------|-------------|
|`{{checkout.shippingReceivable}}`|`boolean`|
|`{{checkout.shippingName}}`| Nombre sistema de Despacho |
|`{{checkout.co_pick_name }}`|Persona que recibe o retira |
|`{{checkout.co_pick_code }}`|RUT o DNI de quien recibe o retira|

## Forma de Pago
| variable | significado |
|----------|-------------|
|`{{checkout.pt_name}}`|Nombre Forma de Pago|
|`{{checkout.pt_id}}`|Tipo de entrega si es `2` es Transferencia Bancaria |
| **Transferencia Bancaria**||
|`{{checkout.pay.commonData.ACCOUNT_NAME}}`|Titular|
|`{{checkout.pay.commonData.PAY_BANK_RUT}}`|RUT|
|`{{checkout.pay.commonData.PAY_BANK_TYPE}}`|Tipo de Cuenta|
|`{{checkout.pay.commonData.PAY_BANK_NAME}}`|Nombre de Banco|
|`{{checkout.pay.commonData.PAY_BANK_ACCOUNT}}`|N° de Cuenta|
|`{{checkout.pay.commonData.PAY_BANK_EMAIL}}`|Email cuenta|

## Detalle de la compra
| variable | significado |
|----------|-------------|
|`{{cart}}`|`object `Detalle de productos comprados|
|`{{checkout.co_total_cart}}`| Total de los Productos |
|`{{checkout.co_shipping_cost}}`| Costo de Despacho |
|`{{checkout.discountCost}}`| Total de Descuentos |
|`{{checkout.total}}`| Total de la Compra ( Total de Productos + Despacho - Descuentos)|

### Detalle de productos comprados
```js
{% for item in cart %}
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


