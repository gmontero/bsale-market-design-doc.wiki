Según el contenido las url del ecommerce están estructuradas de la siguiente forma:

|| URL*|contenido|
| --- | ------ | ------- |
| 1.| `https://misitio.cl` | home/inicio |
| 2.| `https://misitio.cl/blog` | [[Blog]], muestra artículos de tipo blog |
| 3.| `https://misitio.cl/article/nombre-articulo` | artículo |
| 4.| `https://misitio.cl/collection/nombre-coleccion` | [Colección](Variables-de-Colección) |
| 5.| `https://misitio.cl/brand/nombre-coleccion` | [Colección según Marca](Variables-de-Colección) |
| 6.| `https://misitio.cl/search?search_text=` `valor-de-busqueda` | [Busqueda](Variables-de-Colección) |
| 7.| `https://misitio.cl/product/nombre-producto` | [Productos](Variables-para-Productos) |
| 8.| `https://misitio.cl/cart/display/` | [[Carro]] |
| 9.| `https://misitio.cl/form/nombre-formulario/` | [[Formularios]]  |
| 10.| `https://misitio.cl/form/save/nombre-formulario/` | [Formulario enviado](Formularios) |
| 11.| `https://misitio.cl/form/error/nombre-formulario/` | [Formulario error de envio](Formularios) |
|12.| `https://misitio.cl/sheet/nombre-pagina` | [páginas tipo sheet](Variables-de-Paginas-Sheet) |
|13.| `https://misitio.cl/checkout` | página de pago |
> Todos los sitios en `Bsale` son `https`

### Variables de url

|Variable|contenido| formato | 
| ------ | ------- | ------- |
| `{{canonical_url}}` | url del home/inicio | `https://misitio.com/` |
| `{{current_url}}` | url de la pagina visitada | `https://misitio.com/pagina-visitada` |
| `{{url_checkout}}` | página del checkout |`/checkout`
| `{{url_checkout}}` | url del home/inicio| `/`

## Evaluar cual es la url actual 

```django
{% if current_url contains "/product/" %}
   es un producto
{% elsif current_url contains "/collection/" %}
   es una colección
{% elsif current_url contains "/brand/" %}
   es una colección de marcas
{% elsif current_url contains "/blog/" %}
   blog
{% else %}
   es otra página
{% endif %}
  etc...
```



