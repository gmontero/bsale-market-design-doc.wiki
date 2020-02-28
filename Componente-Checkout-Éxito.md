* [[Variables | Checkout Éxito]]

## `Componente` Checkout Éxito

```django
{{ 'load checkout' | get_component }}
<!-- v2 --->
<div class="container">
    <div class="row">
        {% if checkout.numberDocumentTax > 0 %}
            <div class="col-12 my-2 text-right">
                Número de Documento: {{checkout.numberDocumentTax}}
            </div>
        {% endif %}
        <section class="col-md-6 col-lg-4">
            <div class="card mb-3">
                <h5 class="card-header">Tus Datos</h5>
                <ul class="list-group list-group-flush">
                    <li class="list-group-item">
                        <strong>{{checkout.name}} {{checkout.lastName}}</strong>
                    </li>
                    {% if checkout.clientCode %}
                    <li class="list-group-item">
                        {% if site.country | upper == "CHILE" %}
                        <span class="badge badge-pill badge-light">Rut</span>
                        {%else %}
                        <span class="badge badge-pill badge-light">DNI</span>
                        {% endif %}
                        {{checkout.clientCode}}
                    </li>
                    {% endif %}
                    {% if checkout.phone %}
                    <li class="list-group-item">
                        <span class="badge badge-pill badge-light"><i class="fas fa-phone"></i></span>
                        {{checkout.phone}}
                    </li>
                    {% endif %}
                    <li class="list-group-item">
                        <span class="badge badge-pill badge-light"><i class="far fa-envelope"></i></span>
                        {{checkout.email}}
                    </li>
                </ul>
            </div>
        </section>
        <section class="col-md-6 col-lg-4">
            {%if checkout.storePick == 0%}
                <div class="card mb-3">
                    <h5 class="card-header">Despacho a Domicilio</h5>
                    <ul class="list-group list-group-flush">
                        <li class="list-group-item">
                            <span class="badge badge-pill badge-light">
                                <i class="fas fa-truck"></i>
                            </span> {{checkout.shippingName}}
                        </li>
                        <li class="list-group-item">
                            <div class="row">
                                <div class="col-auto pr-2">
                                    <span class="badge badge-pill badge-light">
                                        <i class="fas fa-map-marker-alt"></i>
                                    </span>
                                </div>
                                <div class="col pl-0">
                                    {{checkout.street | capitalize }}
                                    {% if checkout.buildingNum %} Depto. {{checkout.buildingNum}} {%endif%}</br>
                                    {{checkout.cityZone | capitalize }}</br>
                                    {{checkout.state | capitalize }}{% if checkout.postcode.size > 0 %}, {{checkout.postcode}}{%endif%}
                                </div>
                            </div>
                        </li>
                    </ul>
                    {% if checkout.shippingComment.size > 0 %}
                        <div class="card-footer">
                            <i>"{{checkout.shippingComment | capitalize | strip }}"</i>
                        </div>
                    {% endif %}
                </div>
            {% else %}
                <div class="card mb-3">
                    <h5 class="card-header">Tienda de Retiro</h5>
                    <div class="card-body">
                        <h5 class="card-title">{{storeDeliveredInfo.name}}</h5>
                        <div class="row">
                            <div class="col-auto pr-2">
                                <span class="badge badge-pill badge-light">
                                    <i class="fas fa-map-marker-alt"></i>
                                </span>
                            </div>
                            <div class="col pl-0">
                                {{storeDeliveredInfo.address}}</br>
                                {% if storeDeliveredInfo.municipality %}
                                    {{storeDeliveredInfo.municipality}},
                                {% endif %}
                                {% if storeDeliveredInfo.city %}
                                    {{storeDeliveredInfo.city }},
                                {% endif %}
                                {% if storeDeliveredInfo.country %}
                                    {{storeDeliveredInfo.country}}
                                {%endif%}
                                <div class="mt-2">
                                    {% capture map %}{{storeDeliveredInfo.address}} {{storeDeliveredInfo.municipality}} {{storeDeliveredInfo.city }} {{storeDeliveredInfo.country}}{%endcapture%} 
                                    <a  class="d-print-none btn-sm btn-primary" 
                                        href="https://www.google.com/maps/place/{{map | url_encode}}"
                                        target="_blank">Ver Mapa</a>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
                {% if checkout.pickName != "" %}
                <div class="card mb-3">
                    <h5 class="card-header">Persona Autorizada para Retirar</h5>
                    <div class="card-body">
                        <strong class="text-capitalize">{{checkout.pickName}}</strong><br>
                        {% if site.country | upper == "CHILE" %}
                            <span class="badge badge-pill badge-light">Rut</span>
                        {%else %}
                            <span class="badge badge-pill badge-light">DNI</span>
                        {% endif %} 
                        {{checkout.pickCode}}
                    </div>
                </div>
                {% endif %}
            {% endif %}
        </section>
        {% if checkout.pay.id != 2 %}
        <section class="col-md-12 col-lg-4">
            <div class="card mb-3">
                <h5 class="card-header">Forma de Pago</h5>
                {% if checkout.pay.image.size > 0 %}
                    <img src="{{checkout.pay.image }}" 
                    class="card-img-top" 
                    alt="{{checkout.pay.name}}" title="{{checkout.pay.name}}">
                {% else %}
                    <div class="card-body">
                        <h5>{{checkout.pay.name}}</h5>
                    </div>
                {% endif %}
                <ul class="list-group list-group-flush">
                    <li class="list-group-item">
                        Monto pagado: <strong>{{checkout.total | money_filter}}</strong>
                    </li>
                    <li class="list-group-item">
                        <span class="badge badge-pill badge-light px-1">
                            <i class="far fa-calendar-check"></i>
                        </span> {{checkout.createAtZone |  date: "%d/%m/%y %H:%M"}}
                    </li>
                </ul>
                {% if checkout.pay.commonData.PAY_DISCOUNT.size > 0 %}
                    <div class="card-footer">
                        {{checkout.pay.commonData.PAY_DISCOUNT}}% de descuento con este medio de pago
                    </div>
                {% endif %}
            </div>
        </section>
        {%else %}
        <section class="col-md-12 col-lg-4">
            <div class="card mb-3">

                <h5 class="card-header">Forma de pago</h5>
                <div class="card-body">
                    <h5 class="card-title">Tranferencia Bancaria </h5>
                    <p class="cart-text mb-0">
                        Monto a trasferir: <strong>{{checkout.total | money_filter}}</strong>
                    </p>
                    <small class="card-text d-none">Para finalizar tu compra debes hacer una transferencia a esta
                        cuenta</small>
                </div>
                <ul class="list-group list-group-flush">
                    <li class="list-group-item">
                        {{checkout.pay.commonData.PAY_BANK_NAME | capitalize}},
                        {{checkout.pay.commonData.PAY_BANK_TYPE}}</br>
                        <span class="badge badge-pill badge-light px-1">N°</span>
                        {{checkout.pay.commonData.PAY_BANK_ACCOUNT}}
                    </li>
                    <li class="list-group-item">
                        <div class="row">
                            <div class="col-2">
                                <span class="badge badge-pill badge-light">titular</span>
                            </div>
                            <div class="col-10">
                                {{checkout.pay.commonData.ACCOUNT_NAME}}
                            </div>
                            <div class="col-2">
                                {% if site.country | upper == "CHILE" %}
                                <span class="badge badge-pill badge-light">Rut</span>
                                {%else %}
                                <span class="badge badge-pill badge-light">DNI</span>
                                {% endif %}
                            </div>
                            <div class="col-10">
                                {{checkout.pay.commonData.PAY_BANK_RUT}}
                            </div>
                            <div class="col-2">
                                <span class="badge badge-pill badge-light"><i class="far fa-envelope"></i></span>
                            </div>
                            <div class="col-10">
                                {{checkout.pay.commonData.PAY_BANK_EMAIL}}
                            </div>
                        </div>
                    </li>
                </ul>
                <div class="card-footer">
                    <small class="text-muted">Debes realizar <ins>la transferencia desde el sitio web de tu banco</ins>, una vez
                        concretada
                        procederemos a habitar tu compra para <strong>{%if checkout.storePick == 0%} Despacho
                            {% else %} Retiro en tienda {%endif%}</strong> </small>
                    <div class="input-group mt-2 d-print-none">
                        <select id="irbanco" class="custom-select item">
                            <option value="#">Selecciona tu banco</option>
                            {% if site.country == 'Chile' %}
                            <option value="https://www.bci.cl">Banco Bci</option>
                            <option value="https://www.bancochile.cl">Banco de Chile</option>
                            <option value="https://www.bancoestado.cl">Banco Estado</option>
                            <option value="https://www.santander.cl">Banco Santander</option>
                            <option value="https://www.bice.cl">Banco BICE</option>
                            <option value="https://www.bancocredichile.cl">Banco CrediChile</option>
                            <option value="https://www.bancoedwards.cl">Banco Edwards Citi</option>
                            <option value="https://www.bancofalabella.cl">Banco Falabella</option>
                            <option value="https://www.itau.cl">Banco Itaú</option>
                            <option value="https://www.bancoripley.cl">Banco Ripley</option>
                            <option value="https://www.bancosecurity.cl">Banco Security</option>
                            <option value="https://www.corpbanca.cl">CorpBanca</option>
                            <option value="https://www.scotiabankchile.cl">Scotiabank</option>
                            <option value="https://www.scotiabankchile.cl/Scotiabank-Azul/home">Scotiabank Azul (ex
                                BBVA)</option>
                            {% elsif site.country == 'Peru' %}
                            <option value="https://www.agrobanco.com.pe/">Agrobanco</option>
                            <option value="https://www.bancoazteca.com.pe/BancoAztecaPeru/principal/index.htm">Banco
                                Azteca</option>
                            <option value="https://momentosbancocencosud.pe/">Banco Cencosud</option>
                            <option value="https://www.bancomercio.com/elbanco">Banco de Comercio</option>
                            <option value="https://www.viabcp.com/"> BCP | Banco credito de Perú</option>
                            <option value="https://www.bancognb.com.pe/">Banco GNB</option>
                            <option value="https://www.bn.com.pe/">Banco de la Nación</option>
                            <option value="https://www.bancofalabella.pe/home">Banco Falabella</option>
                            <option value="https://www.banbif.com.pe/Personas"> BanBif | Banco Interamericano de
                                Finanzas</option>
                            <option value="https://www.bancoripley.com.pe/">Banco Ripley</option>
                            <option value="https://www.bbvacontinental.pe/">BBVA Continental</option>
                            <option value="https://www.cajaarequipa.pe/">Caja Arequipa</option>
                            <option value="https://www.cajahuancayo.com.pe/">Caja Huancayo</option>
                            <option value="https://www.cmacica.com.pe/">Caja Ica</option>
                            <option value="https://www.cajapiura.pe/">Caja Piura</option>
                            <option value="https://www.cajasullana.pe/">Caja Sullana</option>
                            <option value="https://www.cajatrujillo.com.pe/portalnew/">Caja Trujillo</option>
                            <option value="https://www.efectibono.pe/">Efectibono</option>
                            <option value="https://www.crediscotia.com.pe/">Financiera Crediscotia</option>
                            <option value="https://interbank.pe/">Interbank</option>
                            <option value="https://www.mibanco.com.pe/">Mi Banco</option>
                            <option value="https://www.scotiabank.com.pe/Personas/Default">Scotiabank</option>
                            {% endif %}
                        </select>
                        <div class="input-group-append">
                            <input type="button" value="Ir a mi banco" class="btn btn-secondary"
                                onclick="window.open( $('#irbanco').val(),'banco'); return false;">
                        </div>
                    </div>
                </div>
            </div>
        </section>
        {% endif %}
    </div>
    <!--row-->
    <!----- detalle de compra --------------------------------------------->
    <div class="card">
        <h5 class="card-header">Detalle de tu Compra</h5>
        <ul class="list-group list-group-flush">
            <li class="list-group-item d-none d-lg-block">
                <div class="row h6 my-0">
                    <div class="col-5">
                        Ítem
                    </div>
                    <div class="col text-right">
                        Precio Unitario
                    </div>
                    <div class="col text-right">
                        Cantidad
                    </div>
                    <div class="col text-right">
                        <span>Dcto.</span>
                    </div>
                    <div class="col text-right">
                        Sub total
                    </div>
                </div>     
            </li>
           
            {%for item in cart%}
                <li class="list-group-item">
                    <div class="row text-lg-right">
                        <div class="col-2 col-lg-1">
                        
                            <div class="bs-img-square">
                                <picture>
                                {% if item.image.size > 0 %}
                                    <img src="{{item.image }}">
                                {% endif %}
                                </picture>
                            </div>
                            
                        </div>
                        <div class="col-10 col-lg-4 text-md-left">
                            
                            <strong>{{item.name}}</strong><br>
                            <span class="badge badge-pill badge-light">sku: {{item.sku}}</span>
                        </div>
                        <div class="col-3 col-lg ">
                            {{item.value | money_filter}}
                        </div>
                        <div class="col-3 col-lg">
                            {{item.quantity | round}} <span class="d-lg-none">cant.</span>
                        </div>
                        <div class="col-2 col-lg">
                            {% if item.discount %}
                                {{item.discount}}%
                            {% endif %}
                        </div>
                        <div class="col-4 col-lg text-right">
                            {{item.subTotal| money_filter}}
                        </div>
                    </div>
                </li>
            {%endfor%}
            {% if total_discount > 0 %}
            <li class="list-group-item">
                <div class="row text-right">
                    <div class="col-6 col-md-9">
                          Descuentos totales
                    </div>
                    <div class="col-6 col-md-3">
                        {{total_discount | money_filter}}
                    </div>
                </div>
            </li>
            {% endif %}
            <li class="list-group-item">
                <div class="row text-right">
                    <div class="col-6 col-md-9">
                        </strong>Sub Total</strong>
                    </div>
                    <div class="col-6 col-md-3">
                        {{checkout.totalCart | money_filter}}
                    </div>
                </div>
            </li>
            {%if checkout.shippingReceivable == 0%}
            <li class="list-group-item">
                <div class="row text-right">
                    <div class="col-6 col-md-9">
                        Despacho
                    </div>
                    <div class="col-6 col-md-3">
                        {{checkout.shippingCost | money_filter}}
                    </div>
                </div>       
            </li>
            {% endif %}
            <li class="list-group-item">
                <div class="row text-right h4 mb-0">
                    <div class="col-6 col-md-9">
                            Total
                    </div>
                    <div class="col-6 col-md-3">
                        {{checkout.total | money_filter}}
                    </div>
                </div>
            </li>
        </ul>
    </div>
    <div class="text-right d-print-none my-3">
        <a href="{{url_home}}" class="btn btn-secondary">
            <i class="fas fa-store"></i> Volver a la tienda
        </a>
        <button class="btn btn-success" onclick="window.print(); return false;">
            <i class="fas fa-print"></i> Imprimir
        </button>
    </div>
</div>
```

## `Componente` Checkout Éxito > Transferencia

```django
<div class="col-lg d-print-none">
    <h5>REALIZAR TRANSFERENCIA</h5>
    <p>Ingresa a tu banco para realizar para la tranferencia electrónica a la siguiente cuenta:</p>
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
     procederemos a habitar tu compra para {%if checkout.co_store_pick == 0%} Despacho {% else %} Retiro en tienda {%endif%} </p>
    <div class="input-group mb-3">
        <select id="irbanco" class="custom-select item">
        <option value="#">Selecciona tu banco</option>
        {% if site.country == 'Chile' %}
            <option value="https://www.bci.cl">Banco Bci</option>
            <option value="https://www.bancochile.cl">Banco de Chile</option>
            <option value="https://www.bancoestado.cl">Banco Estado</option>
            <option value="https://www.santander.cl">Banco Santander</option>
            <option value="https://www.bice.cl">Banco BICE</option>
            <option value="https://www.bancocredichile.cl">Banco CrediChile</option>
            <option value="https://www.bancoedwards.cl">Banco Edwards Citi</option>
            <option value="https://www.bancofalabella.cl">Banco Falabella</option>
            <option value="https://www.itau.cl">Banco Itaú</option>
            <option value="https://www.bancoripley.cl">Banco Ripley</option>
            <option value="https://www.bancosecurity.cl">Banco Security</option>
            <option value="https://www.corpbanca.cl">CorpBanca</option>
            <option value="https://www.scotiabankchile.cl">Scotiabank</option>
            <option value="https://www.scotiabankchile.cl/Scotiabank-Azul/home">Scotiabank Azul (ex BBVA)</option>
        {% elsif site.country == 'Peru' %}
            <option value="https://www.agrobanco.com.pe/">Agrobanco</option>
            <option value="https://www.bancoazteca.com.pe/BancoAztecaPeru/principal/index.htm">Banco Azteca</option>
            <option value="https://momentosbancocencosud.pe/">Banco Cencosud</option>
            <option value="https://www.bancomercio.com/elbanco">Banco de Comercio</option>
            <option value="https://www.viabcp.com/"> BCP | Banco credito de Perú</option>
            <option value="https://www.bancognb.com.pe/">Banco GNB</option>
            <option value="https://www.bn.com.pe/">Banco de la Nación</option>
            <option value="https://www.bancofalabella.pe/home">Banco Falabella</option>
            <option value="https://www.banbif.com.pe/Personas"> BanBif | Banco Interamericano de Finanzas</option>
            <option value="https://www.bancoripley.com.pe/">Banco Ripley</option>
            <option value="https://www.bbvacontinental.pe/">BBVA Continental</option>
            <option value="https://www.cajaarequipa.pe/">Caja Arequipa</option>
            <option value="https://www.cajahuancayo.com.pe/">Caja Huancayo</option>
            <option value="https://www.cmacica.com.pe/">Caja Ica</option>
            <option value="https://www.cajapiura.pe/">Caja Piura</option>
            <option value="https://www.cajasullana.pe/">Caja Sullana</option>
            <option value="https://www.cajatrujillo.com.pe/portalnew/">Caja Trujillo</option>
            <option value="https://www.efectibono.pe/">Efectibono</option>
            <option value="https://www.crediscotia.com.pe/">Financiera Crediscotia</option>
            <option value="https://interbank.pe/">Interbank</option>
            <option value="https://www.mibanco.com.pe/">Mi Banco</option>
            <option value="https://www.scotiabank.com.pe/Personas/Default">Scotiabank</option>
        {% endif %}
        </select>
        <div class="input-group-append">
            <input  type="button"  value="Ir a mi banco" 
                class="btn btn-secondary"
                onclick="window.open( $('#irbanco').val(),'banco'); return false;">
        </div>
    </div>
</div>
```