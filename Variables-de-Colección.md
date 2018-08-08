url: /collection/[nombre colección]

Colección corresponde a un grupo de productos.

Se utiliza:
```
     {{collection.title}} 
     {{collection.description}}
     {{collection.link}}
     {{collection.size}}
     {{collection.limitPrice}}
     {{collection.limitPrice.maxPrice}}
     {{collection.limitPrice.minPrice}}
     {{collection.attributes}}
     {{collection.sorting}}
     {{collection.products}}
```

| variable | descripción |
| -------- | ----------- |
| `{{collection.title}}` | Corresponde al Nombre de la Colección |
| `{{collection.link}}` | Corresponde al **Link** de la Colección |
| `{{collection.size}}` | Corresponde a la **Cantidad de ítem** en la Colección |
| `{{collection.limitPrice}}` | `objeto` que trae el precio más alto y más bajo en un producto dentro de la colección |
| `{{collection.limitPrice.maxPrice}}` | precio mas alto |
| `{{collection.limitPrice.minPrice}}` | precio mas bajo |
| `{{collection.attributes}}` | `objeto` Atributos de los productos asociados en la Colección. |
| `{{collection.sorting}}` | ***en Beta*** |
| `{{collection.products}}` | `objeto` Corresponde a los **Productos** de la colección.|



## Mostrar los productos de una colección

``` css
{% for product in collection.products %}
     {{product.title}}
     {{product.id}}
     {{product.id_producto}}
     {{product.notice}}
     {{product.variant_price}}
     {{product.variant_id}}
     {{product.default_image}}
     {{product.price_list}}
     {{product.video_url}}
     {{product.link}}
     {{product.description}}
     {{product.has_decimal}}
     {{product.discount_rate}}
     {{product.discount_name}}
     {{product.discount_cant}}
     {{product.final_price}}
     {{product.brand.id}}
     {{product.brand.name}}
     {{product.brand.LogoImg}}
     {{product.brand.link}}
{% endfor%}


```


***

## Link:
Corresponde a url de la colección (/collection/[nombre colección]).

Se utiliza:

```

{{link}}

```

***
## Stock de un producto

Para obtener el stock del producto debes definir una nueva variable dentro del arreglo {%for%}

```js
{% for product in collection %}
   {% assign producto_stock = product.id | get_product_stock %} // define la variable producto_stock
   {{ product_stock }} // llama a la variable
{% endfor %}
```

## Total_Page:
Corresponde a la cantidad de páginas que se imprimirán.

Se utiliza:

```

{{total_page}}

```

***

## Total_item:
Corresponde a la cantidad de productos existentes en la colección.

Se utiliza:

```

{{total_item}}

```

***

## Item_per_page:
Corresponde a la cantidad de productos que se muestran por página.

Se utiliza:

```

{{item_per_page}}

```

***