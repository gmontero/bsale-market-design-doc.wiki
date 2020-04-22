

## Compra Realizada

| variable | significado | 
| -------- | ----------- |
|`{{site.logo}}`| logo de la empresa | 
|`{{store}}`| nombre de la empresa | 
|`{{checkout.num_doc_tributario}}`| Número de documento |
|`{{checkout.co_created_at}}`|Fecha Pedido _**aplicar [[Filtros de Fecha]]**_|
|`{{checkout.co_store_pick}}`| `0` Despacho <br/> `1` Retiro en Tienda  |
| **Información del Cliente** ||
|`{{{{checkout.co_name}}}}`|Nombre|
|`{{checkout.co_last_name}}`| Apellido|
|`{{checkout.co_pick_name}}`|  |
|`{{checkout.co_email}}`|Email|
|`{{checkout.co_phone}}`|Teléfono|
|`{{checkout.co_pick_code}}`|rut o dni|
|**Dirección del Cliente**||
|`{{checkout.co_street}}`|Calle|
|`{{checkout.co_building_num}}`| Departamento u Oficina|
|`{{checkout.co_city_zone}}`||
|`{{checkout.co_shipping_comment}}`| Comentario del cliente |
|`{{checkout.shippingName}}`| Sistema de Despacho|
| **Forma de pago**
|`{{checkout.pt_name}}`|Nombre Forma de Pago|
|`checkout.pt_id`|Tipo </br> `2` transferencia Bancaria |
| **Transferencia Bancaria**||
|`{{checkout.pay.commonData.ACCOUNT_NAME}}`|Titular|
|`{{checkout.pay.commonData.PAY_BANK_RUT}}`|RUT|
|`{{checkout.pay.commonData.PAY_BANK_TYPE}}`|Tipo de Cuenta|
|`{{checkout.pay.commonData.PAY_BANK_NAME}}`|Nombre de Banco|
|`{{checkout.pay.commonData.PAY_BANK_ACCOUNT}}`|N° de Cuenta|
|`{{checkout.pay.commonData.PAY_BANK_EMAIL}}`|Email cuenta|
|**Forma de Entrega**||
|`{{checkout.shippingReceivable}}`|`boolean`|
|`{{checkout.shippingName}}`| Nombre sistema de Despacho |
|`{{checkout.co_pick_name }}`|Persona que recibe o retira |
|`{{checkout.co_pick_code }}`|RUT o DNI de quien recibe|





