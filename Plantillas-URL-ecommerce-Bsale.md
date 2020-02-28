Según el contenido las url del ecommerce están estructuradas de la siguiente forma:

|    | URL*|Plantilla|
| --- | ------ | ------- |
| 1. | `https://misitio.cl` | **Inicio** |
| 2. | `/blog` | [**Blog**](Blog-y-Artículos), muestra artículos de tipo blog |
| 3. | `/article/nombre-articulo` | [**Artículo**](Blog-y-Artículos) |
| 4. | `/collection/nombre-coleccion` | [**Colección**](Colección,-Marcas-y-Búsqueda) |
| 5. | `/brand/nombre-coleccion` | [**Marca**](Colección,-Marcas-y-Búsqueda) |
| 6. | `/search?search_text=` `valor-de-busqueda` | [**Búsqueda**](Colección,-Marcas-y-Búsqueda) |
| 7. | `/product/nombre-producto` | [**Productos**](Productos) |
| 8. | `/cart/display/` | [**Carro**](Carro) |
| 9. | `/form/nombre-formulario/` | [**Formularios**](Formularios)  |
| 10.| `/form/save/nombre-formulario/` | [**Formulario** enviado](Formularios) |
| 11.| `/form/error/nombre-formulario/` | [**Formulario** error de envio](Formularios) |
| 12.| `/sheet/nombre-pagina` | [Páginas tipo sheet](Variables-de-Paginas-Sheet) |
| 13.| `/checkout` | página de pago `externo` |
| 14.| `/checkout/success/[código validación {token}]`|[**Checkout Éxito**](Checkout-Éxito) |
| 15.| `/login/`  | Login `externo`
> * Todos los sitios en `Bsale` son `https`
> * Las plantillas **Externas** no son editables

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



