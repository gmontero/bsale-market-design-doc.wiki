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




## Componentes
### Checkout éxito
```django
{{ 'load checkout' | get_component }}
<div class="container">
    <section class="row">
        <h1 class="col-12 text-center">Resumen de Compra</h1>
        <div class="col-md">
            <h5>DATOS DE CONTACTO</h5>
            <table class="table table-bordered table-sm table-hover">
                <tbody>
                    <tr><th scope="row"> Nombre </th><td> {{checkout.name}} {{checkout.lastName}}  </td></tr>
                    <tr><th scope="row"> e-mail  </th><td> {{checkout.email}} </td></tr>
                    <tr><th scope="row"> Teléfono  </th><td> {{checkout.phone}} </td></tr>
                </tbody>
            </table>
            
            <h5>FORMA DE PAGO</h5>
            <!-- Trae los datos desde formas de pago Transferencia -->
            <table class="table table-bordered table-sm table-hover">
                <tbody>
                    <tr>
                        <th scope="row">Tipo</th>
                        <td>{% if checkout.pay.image.size > 0 %}
                                <img src="{{checkout.pay.image }}" class="img-fluid" title="{{checkout.pay.name}}">
                            {% else %}
                                {{checkout.pay.name}}
                            {% endif %}
                        </td>
                    </tr>
                    {% if checkout.pay.commonData.PAY_DISCOUNT.size > 0 %}
                        <tr><th scope="row">Descuento</th><td>{{checkout.pay.commonData.PAY_DISCOUNT}}%</td></tr>
                    {% endif %}
                </tbody>
            </table>
        </div>
        <div class="col-md">
            {%if checkout.co_store_pick == 0%}
                    <h5>DATOS DESPACHO</h5>
                    <table class="table table-bordered table-sm table-hover">
                        <tbody>
                            <tr><th scope="row">{% if site.country == "Chile" %} Región{%else%}Departamento{%endif%}   </th><td>  {{checkout.state}} </td>
                            <tr><th scope="row">{% if site.country == "Chile" %} Comuna{%else%}Distrito{%endif%}   </th><td>  {{checkout.cityZone}} </td>
                            <tr><th scope="row">Dirección </th><td> {{checkout.street}}  </td>
                            <tr><th scope="row">N° Departamento  </th><td> {{checkout.buildingNum}}  </td>
                            {% if checkout.postcode.size > 0 %}
                            <tr><th scope="row">Código Postal </th><td> {{checkout.postcode}}  </td>
                            {% endif%}
                            <tr><th scope="row"> Servicio de Despacho </th><td> {{checkout.shippingName}}  </td>
                            <tr><th scope="row"> Comentarios  </th><td>  {{checkout.shippingComment}}  </td>
                            
                        </tbody>
                    </table>
            {%else%}
                <h5>DATOS RETIRO</h5>
                <table class="table table-bordered table-sm table-hover">
                    <tbody>
                        <tr><th scope="row"> Nombre  </th><td>{{checkout.pickName}} </td>
                        {% if checkout.pickCode != '' %}
                            <tr><th scope="row"> {% if site.country == "Chile" %} RUT:{%else%}DNI:{%endif%}  </th><td>{{checkout.pickCode}} </td>
                        {% else %}
                            <tr><th scope="row">Teléfono</th><td>{{checkout.phone}} </td>
                        {% endif %}
                    </tbody>
                </table>
            {%endif%}
        </div>
        {%if checkout.pay.id == 2%}
            {{ 'checkout exito > transferencia' | get_component }}
        {%endif%}
    </section>
     <!----- detalle de compra --------------------------------------------->
    <section class="row">
        <h5 class="col-12">
            RESUMEN DE TU COMPRA
        </h5>
        <div class="col-12  d-none d-md-block">
            <div class="row h6 py-3">
                <div class="col-4">
                    Ítem
                </div>
                <div class="col">
                    SKU
                </div>
                <div class="col text-right">
                    Precio Unitario
                </div>
                <div class="col text-center">
                    Cantidad
                </div>
                <div class="col text-right">
                    Sub total
                </div>
            </div>
        </div>
        <section class="col-12 position-relative">
            <div style="position:absolute; right:40%; opacity: .2; transform: rotate(-45deg);">
                <img src="{{site.logo | image_url: 'M'}}">
            </div>
            {%for detail in cart%}
                <div class="row py-3 border-top">
                    <div class="col-12 col-md-4">
                        {{detail.cd_item_name}}
                    </div>
                    <div class="col-12 col-md">
                        <span class="d-md-none badge badge-light">SKU</span> {{detail.codigo_variante_producto}}
                    </div>
                    <div class="col-5 col-md text-right">
                        {{detail.cd_unit_value | money_filter}}
                    </div>
                    <div class="col-2 col-md text-right">
                        {{detail.cd_q | round}}
                    </div>
                    <div class="col-5 col-md text-right">
                        {{detail.cd_sub_total| money_filter}}
                    </div>
                </div>
            {%endfor%}
        </section>
        <!----- detalle de compra :end------------------------------------------>
        <div class="col-12">
            <div class="row border-top py-3">
                <div class="col-6 col-sm-9 text-right">
                    </strong>Sub Total</strong>
                </div>
                <div class="col-6 col-sm-3 text-right">
                    <strong>{{checkout.co_total_cart | money_filter}}</strong>
                </div>
            </div><!--Oculta si es por pagar-->
            {%if checkout.shippingReceivable == 0%}
                <div class="row">
                    <div class="col-6 col-sm-9 text-right">
                        <strong>Transporte</strong>
                    </div>
                    <div class="col-6 col-sm-3 text-right">
                        <strong>{{ checkout.co_shipping_cost | money_filter }}</strong>
                    </div>
                </div>
            {% endif %}
             <div class="row text-right">
                <div class="col-6 col-sm-9">
                    <strong>Descuento</strong>
                </div>
                <div class="col-6 col-sm-3">
                    <strong>{{checkout.discountCost | money_filter}}</strong>
                </div>
            </div>
            <div class="row text-right">
                <h4 class="col-6 col-sm-9">
                    Total
                </h4>
                <div class="col-6 col-sm-3 h4">
                    {{checkout.total | money_filter}}
                </div>
            </div>
        </div>
    </section>
    <div class="text-right d-print-none">
        <a href="{{url_home}}" class="btn btn-secondary">
            <i class="fas fa-store"></i> ir a Empresa
        </a>
        <button class="btn btn-success btn-secondary" onclick="window.print(); return false;" >
            <i class="fas fa-print"></i> Imprimir
        </button>
    </div>
</div>
```

### Checkout éxito > transferencia 
```django
<div class="col-lg d-print-none">
    <h5>REALIZAR TRANSFERENCIA</h5>
    <p>Ingresa a tu banco para realizar la tranferencia electrónica a la siguiente cuenta:</p>
    <table class="table table-bordered table-sm table-hover">
        <tbody>
            <tr><th scope="row">Banco</th><td>{{checkout.pay.commonData.PAY_BANK_NAME | capitalize}}</td></tr>
            <tr><th scope="row">Tipo de Cuenta</th><td>{{checkout.pay.commonData.PAY_BANK_TYPE}}</td></tr>
            <tr><th scope="row">N° Cuenta</th><td>{{checkout.pay.commonData.PAY_BANK_ACCOUNT}}</td></tr>
            <tr><th scope="row">Titular</th><td>{{checkout.pay.commonData.ACCOUNT_NAME}}</td></tr>
            <tr><th scope="row">RUT</th><td>{{checkout.pay.commonData.PAY_BANK_RUT}}</td></tr>
            <tr><th scope="row">e-mail</th><td>{{checkout.pay.commonData.PAY_BANK_EMAIL}}</td></tr>
        </tbody>
    </table>
    <p>Debes realizar la transferencia desde el sitio web de tu banco, una vez concretada 
     procederemos a habilitar tu compra para {%if checkout.co_store_pick == 0%} Despacho {% else %} Retiro en tienda {%endif%} </p>
    <div class="input-group mb-3">
        <select id="irbanco" class="custom-select item" oninvalid="this.setCustomValidity('Selecciona un banco')">
            <option value="#" selected disabled>Escoge tu Banco</option>
            {% case site.countryIso %}
                {% when 'cl' %}
                    <!-- bancos de chile -->
                    
                    <option value="https://www.bice.cl">Banco BICE</option>
                    <option value="https://www.bancochile.cl">Banco Chile</option>
                    <option value="https://www.bancoconsorcio.cl">Banco Consorcio</option>
                    <option value="https://www.bancocredichile.cl">Banco CrediChile</option>
                    <option value="https://www.bancoedwards.cl">Banco Edwards Citi</option>
                    <option value="https://www.bancoestado.cl">Banco Estado</option>
                    <option value="https://www.bancofalabella.cl">Banco Falabella</option>
                    <option value="https://www.bancointernacional.cl/">Banco Internacional</option>
                    <option value="https://www.itau.cl">Banco Itaú</option>
                    <option value="https://www.bancoripley.cl">Banco Ripley</option>
                    <option value="https://www.santander.cl">Banco Santander</option>
                    <option value="https://www.bancoedwards.cl">Banco Edwards Citi</option>
                    <option value="https://www.bancosecurity.cl">Banco Security</option>
                    <option value="https://www.bci.cl">Banco Bci</option>
                    <option value="https://www.corpbanca.cl">CorpBanca</option>
                    <option value="https://www.scotiabankchile.cl">Scotiabank</option>
                    <option value="https://www.scotiabankchile.cl/Scotiabank-Azul/home">Scotiabank Azul (ex BBVA)</option>
                {% when 'pe' %}
                    <!-- bancos de perú -->
                    <optgroup label="Bancos">
                        <option value="https://www.agrobanco.com.pe/">Agrobanco</option>
                        <option value="https://www.banbif.com.pe/Personas"> BanBif | Banco Interamericano de Finanzas</option>
                        <option value="https://www.bancoazteca.com.pe/">Banco Azteca</option>
                        <option value="https://www.bancomercio.com/elbanco">Banco de Comercio</option>
                        <option value="https://www.bn.com.pe/">Banco de la Nación</option>
                        <option value="https://www.bancofalabella.pe/home">Banco Falabella</option>
                        <option value="https://www.bancognb.com.pe/">Banco GNB</option>
                        <option value="https://www.bancoripley.com.pe/">Banco Ripley</option>
                        <option value="https://www.bbvacontinental.pe/">BBVA Continental</option>
                        <option value="https://www.viabcp.com/"> BCP | Banco credito de Perú</option>
                        <option value="https://interbank.pe/">Interbank</option>
                        <option value="https://www.mibanco.com.pe/">Mi Banco</option>
                        <option value="https://www.crediscotia.com.pe/">Financiera Crediscotia</option>
                        <option value="https://www.scotiabank.com.pe/Personas/Default">Scotiabank</option>
                    </optgroup>
                    <optgroup label="Cajas">
                        <option value="https://www.cajaarequipa.pe/">Caja Arequipa</option>
                        <option value="https://www.cajahuancayo.com.pe/">Caja Huancayo</option>
                        <option value="https://www.cmacica.com.pe/">Caja Ica</option>
                        <option value="https://www.cajapiura.pe/">Caja Piura</option>
                        <option value="https://www.cajasullana.pe/">Caja Sullana</option>
                        <option value="https://www.cajatrujillo.com.pe/">Caja Trujillo</option>
                    </optgroup>
            {% endcase %}
        </select>
        <div class="input-group-append">
            <input  type="button"  value="Ir a mi banco" 
                class="btn btn-secondary"
                onclick="window.open( document.getElementById('irbanco').value ,'banco'); return false;">
        </div>
    </div>
</div>
```





