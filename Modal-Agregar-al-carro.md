



```django
<aside class="modal" id="modalAdd" data-bs="modal.add" tabindex="-1" role="dialog" aria-hidden="true">
    <div class="modal-dialog" role="document">
        <div class="modal-content">
            <div class="modal-body">
                <div class="row">
                    <h5 class="col-12">Producto Agregado</h5>
                    {% if product.defaultImage %}
                        <div class="col-4">
                            <img class="img-fluid" src="{product.image}">
                        </div>
                    {%endif%}
                    <div class="col">
                        {product.name}
                        <h4>{product.price}</h4>
                        Cantidad: {product.quantity}
                    </div>
                </div>
            </div>
            <div class="modal-footer">
                <button type="button" class="btn btn-secondary" data-bs="modal.hidden">Seguir Comprando</button>
                <a href="/cart/display/" class="btn btn-primary">Ver mi Carro</a>
            </div>
        </div>
    </div>
</aside>
```