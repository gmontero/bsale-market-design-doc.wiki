Corresponde a la compra completada.

Sobre el componente ver aquí [[Componente Checkout Éxito]]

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
|`{{checkout.clientCode}}`| número de documento de identidad |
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
|`{{total_discount}}`| Suma de todos los descuentos | 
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
|`{{item.quantity}}`|cantidad de unidades|
|`{{item.value}}`|precio unitario del producto|
|`{{item.discount}}`|descuento del producto|
|`{{item.name}}`|nombre del producto|
|`{{item.subTotal}}`|precio final (cantidad * precio unitario)|
|`{{item.id}}`|id del producto|
|`{{item.discountId}}`|id del descuento|
|`{{item.image}}`|imagen del producto|
|`{{item.variantId}}`|id de la variante del producto|
|`{{item.sku}}`|sku del producto|
|`{{item.link}}`|link del producto en el sitio|
|`{{item.description}}`|descripción del producto|







