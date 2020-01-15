> **Necesitas tener cargado Bsale 4.3.0**

Para poder agregar productos desde una colección es necesario que el producto esté dentro de un componente de tipo colección.

Dentro de las estructura `{% for %}`, que dibuja los productos de la colección, debes agregar un botón con el data selector `data-bs="cart.add.collection"`

```django
<button class="btn btn-primary"
        data-bs="cart.add.collection">
        Agregar al carro
</button>
```
### Ejemplo de Componente 

| variables | significado |
| --------- | ----------- |
| `{% assign addToCart %}` | `true`  muestra boton de agregar el carro<br> `false` oculta botón de agregar al carro |
| `{% assign stock %}` | stock del producto utiliza filtro `get_stock_product`|

```django
{% assign addToCart = true %}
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

**El botón no debe ir dentro de una etiqueta de enlace `<a>`. **

## Funcionamiento

Al hacer click sobre el botón: 
1. Si el producto no tiene más de 1 variante agrega la variante por defecto.
2. Si el producto tiene variantes, se dibuja un selector con las variantes. 

Estado inicial 

```django
<div class="bs-product-cart">
   <button class="btn btn-primary"
           data-bs="cart.add.collection">
           Agregar al carro
   </button>
</div>
```
Después de hacer click si el producto tiene variantes

```django
<div class="bs-product-cart">
   
   <select class="custom-select">
      <option value="0"> Selecciona </option>
      <option value="variant.id"> variant.name </option>
      ...
   </select>

   <button class="btn btn-primary"
           data-bs="cart.add.collection">
           Agregar al carro
   </button>
</div>
```


