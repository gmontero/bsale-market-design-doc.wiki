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


