Según el contenido las url del ecommerce están estructuradas de la siguiente forma:

|    | URL*|Plantilla|
| --- | ------ | ------- |
| 1. | `https://misitio.cl` | **Inicio** |
| 2. | `https://misitio.cl/blog` | [**Blog **](Blog-y-Artículos), muestra artículos de tipo blog |
| 3. | `https://misitio.cl/article/nombre-articulo` | [**Artículo**](Blog-y-Artículos) |
| 4. | `https://misitio.cl/collection/nombre-coleccion` | [**Colección**](Colección,-Marcas-y-Búsqueda) |
| 5. | `https://misitio.cl/brand/nombre-coleccion` | [**Marca**](Colección,-Marcas-y-Búsqueda) |
| 6. | `https://misitio.cl/search?search_text=` `valor-de-busqueda` | [**Búsqueda**](Colección,-Marcas-y-Búsqueda) |
| 7. | `https://misitio.cl/product/nombre-producto` | [**Productos**](Productos) |
| 8. | `https://misitio.cl/cart/display/` | [**Carro**](Carro) |
| 9. | `https://misitio.cl/form/nombre-formulario/` | [**Formularios**](Formularios)  |
| 10.| `https://misitio.cl/form/save/nombre-formulario/` | [**Formulario** enviado](Formularios) |
| 11.| `https://misitio.cl/form/error/nombre-formulario/` | [**Formulario** error de envio](Formularios) |
| 12.| `https://misitio.cl/sheet/nombre-pagina` | [Páginas tipo sheet](Variables-de-Paginas-Sheet) |
| 13.| `https://misitio.cl/checkout` | página de pago `externo` |
> Todos los sitios en `Bsale` son `https`

### Variables de url

|Variable|contenido| formato | 
| ------ | ------- | ------- |
| `{{canonical_url}}` | url del home/inicio | `https://misitio.com/` |
| `{{current_url}}` | url de la pagina visitada | `https://misitio.com/pagina-visitada` |
| `{{url_checkout}}` | página del checkout |`/checkout` o `/checkout/login` |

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



