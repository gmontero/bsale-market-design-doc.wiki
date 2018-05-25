url: /product/[nombre producto]

Corresponde a los elementos en venta 


## Variables Liquid 

***

## Title:
Corresponde al nombre del producto.

Se utiliza:

```

{{product.title}}

```

***

## Product:
Corresponde al detalle del producto.

Para el **nombre del producto** se utiliza:
```

{{product.title}}

```

Para el **id del producto en el market** se utiliza:
```

{{product.id}}

```

Para el **id del producto en bsale** se utiliza:
```

{{product.productId}}

```

Para el **texto a destacar del producto** se utiliza:
```

{{product.notice}}

```

Para la **imagen por defecto del producto** se utiliza:
```

{{product.defaultImage}}

```

Para el **id de la lista de precio utilizada para el producto** se utiliza:
```

{{product.priceList}}

```

Para el **link del video de uso del producto** se utiliza:
```

{{product.videoUrl}}

```

Para la **url del producto (/product/[nombre producto])** se utiliza:
```

{{product.link}}

```

Para la **descripción General del producto** se utiliza:
```

{{product.description}}

```

Para la **cantidad en decimal** se utiliza:
```

{{product.hasDecimal}}

```

Para el **% de descuento** se utiliza:
```

{{product.discountRate}}

```

Para el **nombre del descuento** se utiliza:
```

{{product.discountName}}

```

Para el **número de elementos en que rige el descuentonombre del descuento** se utiliza:
```

{{product.discountCant}}

```

Para el **precio final con descuento** se utiliza:
```

{{product.finalPrice}}

```

***

## Description:
Corresponde al grupo/arreglo de descripciones alternativas que presenta un producto.

Se utiliza:
```

{% for descripcion in product.descriptions%}
     {{descripcion.descriptionName}}
     {{descripcion.id}}
     {{descripcion.html}}
     {{descripcion.order}}
     {{descripcion.default}}
{% endfor%}


```

Donde: 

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
Corresponde a las variantes del grupo/arreglo del producto.

Se utiliza:
```

{% for variante in product.variant%}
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
    {%endfor%}


```

Donde: 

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
```

{% for image in product.images%}
	{{image.id}}
	{{image.legendImage}}
	{{image.href}}
{%endfor%}


```

Donde:

* {{image.id}}: Corresponde al **id de la imagen**.
* {{image.legendImage}}: Corresponde al **título/alt de la imagen**.
* {{image.href}}: Corresponde a la **url de la imagen**.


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