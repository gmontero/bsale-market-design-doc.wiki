> **Necesitas tener cargado Bsale 4.3.0**

```django
{% assign agregarCarro = true %}
{% for product in collection %}
    {% if product.classification != 1 %}
        {% assign stock = product.id | get_product_stock %}
    {%endif%}
    <div class="bs-product" data-bs="product" data-info="{{product.id}}">
    ...
      {% if addToCart %}
          <div class="bs-product-cart mt-auto">
          {% if stock < 1 %}
                <button class="btn btn-primary" 
                        disabled>
                        Agotado
                </button>
          {%else%}
                <button class="btn btn-primary"
                        data-bs="cart.add.collection">
                        Agregar al carro
                </button>
          {%endif%}
          </div>
      {%endif%}
   ...
</div>
{% endfor %}
```