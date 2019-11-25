```django
<!-- define plantilla segun tipo de descuento -->

    {% capture discProgresive %}
        <div class="h5"> Precio Normal {price}</div>
        <div class="h3">Sólo {finalPrice}</div>
        <small>Por compras sobre {discountCant} unidades</small>
    {% endcapture %}
        
    {% capture discSingle %}
        <div>Antes <strong style="color:red"><del>{price}</del></strong></div>
        <div> Ahora <span class="h2">{finalPrice}<span></div>
    {% endcapture %}
        
<!-- donde se carga el precio --> 

<div data-bs="product.completePrice" 
     data-info='{
        "progresive" : "{{ discProgresive | strip_newlines | replace: '"','\"' | replace: "'" , '\"'}}",
        "single": "{{ discSingle | strip_newlines | replace: '"','\"' | replace: "'" , '\"'}}"}'>
        
        <!-- plantilla precio por defecto -->
        plantilla de carga
        <span class="h2" data-bs="product.finalPrice">{{ product.finalPrice | money_filter }}</span>
        chao
        <!-- pantilla precio por defecto // fin --> 
    
</div>
```