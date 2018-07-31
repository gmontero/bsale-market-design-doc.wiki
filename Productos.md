Cada producto tiene una página particular dentro del sitio que puedes encontrar como:

```
www.tusitio.cl/product/[nombre producto]
```

## Variables Liquid 

<table>
    <tr>
        <td>{{ product.title }} </td>
        <td>Nombre del Producto</td>
    </tr>
    <tr><td>{{ product.id }} </td><td>ID del producto dentro de tu ecommerce</td></tr>
    <tr><td>{{ product.productId }} </td><td>ID del producto dentro de *Bsale*</td></tr>
    <tr><td>{{ product.notice }} </td><td>Texto a destacar </td></tr>
    <tr><td>{{ product.defaultImage }}</td><td>url de la Imagen por defecto</td></tr>
    <tr><td>{{ product.priceList }} </td><td>ID de la lista de precio</td></tr>
    <tr><td>{{ product.link }}</td><td>url del producto (/product/[nombre-producto])</td></tr>
    <tr><td>{{ product.videoUrl }}</td><td>link del video de uso del producto</td></tr>
    <tr><td>{{ product.description }}</td><td>Descripción general del producto</td></tr>
    <tr><td>{{ product.hasDecimal }}</td><td>Cantidad de Decimales que utiliza</td></tr>
</table>

### Descuentos

<table>
    <tr><td>{{product.discountRate}}</td><td>Porcentaje de ***Descuento***</td></tr>
<tr><td>{{product.discountName}}</td><td>Nombre del ***Descuento***</td></tr>
<tr><td>{{product.discountCant}}</td><td>Unidades desde las cuales se aplica el descuento ***Descuento*** ej: desde 2 productos</td></tr>
</table>

### Precio

<table>
<tr><td>{{product.finalPrice}}</td><td>Precio final del producto aplicando descuentos</td></tr>
</table>

***

## Otras Descripciones:
Un producto puede tener más de una sola descripción general como por ejemplo la ficha técnica para traer esta información a pantalla es necesario realizar un arreglo ``{%for%}`` 

**Se utiliza:**
```

{% for descripcion in product.descriptions%}
     {{descripcion.descriptionName}}
     {{descripcion.id}}
     {{descripcion.html}}
     {{descripcion.order}}
     {{descripcion.default}}
{% endfor%}

```

**Donde:**

* {{descripcion.descriptionName}}: es el **nombre de la descripción**.
* {{descripcion.id}}: Corresponde al **id de la descripción**.
* {{descripcion.html}}: es el **contenido de la descripción**.
* {{descripcion.order}}: Corresponde al **orden de la descripción en la base de datos**.
* {{descripcion.default}}: **define si corresponde a la descripción predeterminada**.

***


## Brand:
Corresponde al detalle de la marca del producto.

Para el **nombre de la marca** se utiliza:
```

{{brand.name}}

```

Para la **url del logo de la marca** se utiliza:
```

{{brand.logoImg}}

```

Para el **id de la marca** se utiliza:
```

{{brand.id}}

```

Para la **url de la marca** se utiliza:
```

{{brand.link}}

```


***


## Variant:
Los Productos se pueden separar en variantes por ejemplo un vendo unos zapatos y tengo un zapata rojo y otro azul cada uno de ellos es una variante. 
Para imprimir las variantes dentro de la página producto debo usar en arreglo {%for%}

**Se utiliza:**
```

{% for variante in variant %}
	{{variante.title}}
	{{variante.price}}
	{{variante.id}}
	{{variante.discountName}}
	{{variante.discountRate}}
	{{variante.discountCant}}
	{{variante.finalPrice}}
	{{variante.hasDecimal}}
	{{variante.sku}}
	{{variante.attributes}}
	{{variante.stock}}
	{{variante.unlimitedStock}}
	{{variante.allowNegativeStock}}
	{{variante.taxes}}
	{{variante.shipping}}
    {% endfor %}

```

**Donde: **

* {{variante.title}}: Corresponde al **título de la variante**.
* {{variante.price}}: Corresponde al **precio de la variante** (sin descuento).
* {{variante.id}}: Corresponde al **id de la variante**.
* {{variante.discountName}}: Corresponde al **nombre del descuento**.
* {{variante.discountRate}}: Corresponde al** % de descuento**.
* {{variante.discountCant}}: Corresponde a la **cantidad de descuento**.
* {{variante.finalPrice}}: Corresponde al **precio con descuento**.
* {{variante.hasDecimal}}: Corresponde al valor con decimal
* {{variante.sku}}: Corresponde al **sku (código)**.
* {{variante.unlimitedStock}}: Definir límite del stock,
* {{variante.allowNegativeStock}}: Permitir vender con stock negativo,
* {{variante.taxes}}: Impuestos asociados a la variante.


***

## Stock:
Corresponde a la cantidad de productos disponibles para la venta.

Se utiliza:
```

{{stock}}

```


***


## Imágenes:
Corresponde a un grupo/arreglo de imágenes del producto.

Se utiliza:

antiguo modelo
```
{% for image in product.images%}
        {{image.id_imagen}}
	{{image.imagen_leyenda}}
	{{image.imagen_url}}
{%endfor%}
```

antiguo modelo
```
{% for image in product.images%}
        {{image.id}}
	{{image.LegendImage}}
	{{image.href}}
        {{image.state}}
{%endfor%}
```

Donde:
<table>
<tr>
<th>Variable Antiagua</th><th>Variable nueva</th><th>Descripción</th>
</tr>
<tr><td>{{image.id}}</td><td>{{image.id_imagen}}</td><td>Corresponde al ID de la imagen.</td></tr>
<tr><td>{{image.imagen_leyenda}} </td><td>{{image.legendImage}}</td><td>Nombre de la variable asociada a la imagen</td></tr>
<tr><td>{{image.imagen_url}} </td><td> {{image.href}}</td><td>Corresponde a la URL de la imagen.</td></tr>
<tr><td></td><td>{{image.state}}</td><td></td></tr>
</table>



***

## Accessories:
Corresponde a un grupo/arreglo de accesorios de un producto.

Se utiliza:
```

{% for product in accessories%}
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

## Related:
Corresponde al grupo/arreglo relacionados a un producto.

Se utiliza:
```

{% for product in related%}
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