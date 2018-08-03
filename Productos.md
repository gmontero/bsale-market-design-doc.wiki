Cada producto tiene una página particular dentro del sitio que puedes encontrar como:

```
www.tusitio.cl/product/[nombre producto]
```

## Información del Producto
| Código | Descripción |
| --------------------- | ------------------- |
| `{{ product.title }}` | Nombre del Producto |
| `{{ product.description }}` | Descripción general del producto |
| `{{ product.link }}` | url del producto `/product/[nombre-producto]` |
| `{{ product.id }}` | ID del producto dentro de tu ecommerce |
| `{{ product.productId }}` | ID del producto dentro de **Bsale**  |
| `{{ product.notice }}` | Texto a destacar |
| `{{ product.defaultImage }}` | url de la Imagen por defecto |
| `{{ product.videoUrl }}` | link del video de uso del producto |
| `{{ product.hasDecimal }}` | Cantidad de Decimales que utiliza |

### Descuento
| Código | Descripción |
| --------------------- | ------------------- |
| `{{product.discountRate}}` | Porcentaje de **Descuento** |
| `{{product.discountName}}` | Nombre del **Descuento** |
| `{{product.discountCant}}` | Número de unidades sobre las que se aplica el descuento **Descuento** ej: desde 2 productos |
### Precio
| Código | Descripción |
| --------------------- | ------------------- |
| `{{ product.priceList }}` | ID de la lista de precio |
| `{{product.variantPrice}}` | Precio del producto sin descuentos |
| `{{product.final_price}}` | Precio final del producto aplicando descuentos |

### Marca
| Código | Descripción |
| --------------------- | ------------------- |
| `{{ product.brand.name }}` | Nombre de la marca |
| `{{product.brand.logoImg}}` | Logo de la marca |
| `{{product.brand.link}}` | url `misitio.com/brand/[nombre marca]` |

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




## Variant:
Los Productos se pueden separar en variantes por ejemplo un vendo unos zapatos y tengo un zapata rojo y otro azul cada uno de ellos es una variante. 
Para imprimir las variantes dentro de la página producto debo usar en arreglo {%for%}

**Se utiliza:**
```js
{% for variante in variant %}
   {{variante.title}}
   {{variante.price}}
   {{variante.id}}
   {{variant.discount.name}}
   {{variant.discount.percent}}
   {{variant.discount.minimumQuantity}}
   {{variante.finalPrice}}
   {{variante.hasDecimal}}
   {{variante.sku}}
   {{variante.unlimitedStock}}
   {{variante.allowNegativeStock}}
   {{variante.taxes}}
   {{variante.shipping.weight}}
   {{variante.shipping.width}}
   {{variante.shipping.lenght}}
   {{variante.shipping.deph}}
{% endfor %}
```
|  Tipo   | Código Antiguo | Código | Descripción |
| --- | -------------- | --------------------- | ------------------- |
|   | `{{variante.descripcion_variante}}` | `{{variante.title}}` | Nombre de la variante |
|   | `{{variante.valor_variante}}` | `{{variante.price}}` | `número` Precio de la variante |
|   | `{{variante.id_variante_producto}}` |  `{{variante.id}}` | `número` id de la variante |
| Descuento  | `{{variante.discount_name}}` |  `{{variant.discount.name}}` | Nombre del Descuento |
| Descuento | `{{variante.discount_rate}}` |  `{{variant.discount.percent}}` | `número` Porcentaje de Descuento |
|  Descuento | `{{variante.discount_cant}}` | `{{variant.discount.minimumQuantity}}` | Cantidad Mínima de productos para que se aplique el descuento |
|    | `{{variante.final_price}}` |  `{{variante.finalPrice}}` | `numero`Precio con Descuento |
|    | `{{variante.permite_decimal}}` |  `{{variante.hasDecimal}}` |  |
|    |  | `{{variante.sku}}` | Sku de la variante |
|   |  | `{{variante.unlimitedStock}}` | `boolean`  |
|   |  | `{{variante.allowNegativeStock}}` | `boolean` |
|   |  | `{{variante.taxes}}` | Impuestos totales aplicados a un producto |
| Shipping  |  | `{{variante.shipping.weight}}` | Peso del producto|
| Shipping  |  | `{{variante.shipping.width}}` | Ancho de la caja producto|
| Shipping  |  | `{{variante.shipping.lenght}}` | Largo de la caja del producto|
| Shipping  |  | `{{variante.shipping.deph}}` | Profundidad de la caja del producto |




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

| Variable Antigua | Variable Nueva | Descripción |
| ---------------- | -------------- | ----------- |
| {{image.id}} | {{image.id_imagen}} | Corresponde al ID de la imagen.|
| {{image.imagen_leyenda}} | {{image.legendImage}} | Nombre de la variable asociada a la imagen|
| {{image.imagen_url}} | {{image.href}} | Corresponde a la URL de la imagen.|
||{{image.state}}| test |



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