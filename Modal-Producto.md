# Models por defecto

## Modal Agregar al Carro

```django
<aside class="modal" id="modalAdd" data-bs="modal.add" tabindex="-1" role="dialog" aria-hidden="true">
    <div class="modal-dialog" role="document">
        <div class="modal-content">
            <div class="modal-body">
                <div class="row">
                    <h5 class="col-12">Producto Agregado</h5>
                    <div class="col-4">
                        <img class="img-fluid" src="{product.image}">
                    </div>
                    <div class="col-8">
                        {product.name}
                        <h4>{product.price}</h4>
                        cantidad: {product.quantity}
                    </div>
                </div>
            </div>
            <div class="modal-footer">
                <button type="button" class="btn btn-secondary" data-bs="modal.hidden">Continuar Comprando</button>
                <a href="/cart/display/" class="btn btn-primary">Ver mi Carro</a>
            </div>
        </div>
    </div>
</aside>
```
| variable | valor | 
| -------- | ------ | 
|`{product.image}`| imagen del producto, imagen por defecto. no funciona dentro de la colección | 
| `{product.name}` | nombre del producto (producto + variante)| 
|`{product.sku}`| sku de la variante agregada | 
|`{product.quantity}`| cantidad agregada | 


## Modal Encargar 
```django
<!-- 
    IMPORTANTE
    necesita un formulario encargar con los siguiente campos:
    
    1.- nombre_producto     (campo)
    2.- sku_producto        (campo)
    3.- enlace_producto     (campo)
    4.- nombre              (campo)
    5.- e-mail              (campo)
    6.- mensaje             (area)
    
    NO SE PUEDEN CAMBIAR LOS NOMBRES, se pueden agregar otros campos pero necesita estos para funcionar 
-->

<aside class="modal" id="modalOrder" data-bs="modal.order" tabindex="-1" role="dialog" aria-hidden="true">
    <div class="modal-dialog" role="document">
        <div class="modal-content">
            <div class="modal-body">
                <h5>Encargar producto</h5>
                {{ "encargar" | print_form: "Gracias por contactarnos", "Encargar", "", "false" }}
            </div>
        </div>
    </div>
</aside>
```