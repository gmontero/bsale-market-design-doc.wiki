url: /collection/[nombre colección]

Colección corresponde a un grupo de productos.

Se utiliza:
```

     {{collection.title}} 
     {{collection.link}}
     {{collection.size}}
     {{collection.limitPrice}}
     {{collection.attributes}}
     {{collection.sorting}}
     {{collection.products}}


```

Donde:

* {{collection.title}} : Corresponde al **Nombre de la Colección**.
* {{collection.link}} : Corresponde al **Link** de la Colección.
* {{collection.size}} : Corresponde a la **Cantidad de ítem** en la Colección.
* {{collection.limitPrice}} : Corresponde al **Mínimo y máximo precio** en la Colección.
* {{collection.attributes}} : **Atributos asociados a los productos asociados** en la Colección.
* {{collection.sorting}} : Corresponde a la **Forma de ordenar la Colección**.
* {{collection.products}} : Corresponde a los **Productos** de la colección.


***


## Variables Liquid 

***

## Title:
Corresponde al nombre de la colección.

Se utiliza:

```

{{collection.title}}

```

***

## Collection:
Corresponde al grupo/arreglo de productos.

Se utiliza "for". Ejemplo:
```

{% for product in collection %}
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