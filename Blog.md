> # Blog aun no tiene soporte para [[paginado | Componente Paginación]]

url: /blog

Corresponde al conjunto de artículos habilitados para desplegarse como blog


## Variables Liquid 

| variable | valor | 
| -------- | ----- |
| `{{articles}}` | `object` conjunto de todos los artículos | 

## Articles:
Corresponde al grupo/arreglo de artículos.

Se utiliza `for` Ejemplo:

```django
{% for article in articles %}
     {{article.title}}
     {{article.content}}
     {{article.modify_date}}
     {{article.link}}
     {{article.created}}
     {{article.imagen}}
{% endfor %}

```
| variable | valor | 
| -------- | ----- |
|`{{article.title}}`| `string` Título del artículo |
|`{{article.content}}`| `html` Contenido del articulo  |
|`{{article.created}}`| `string`Fecha de creación del artículo |
|`{{article.modify_date}}`| `string` Fecha de modificacion del artículo |
|`{{article.link}}`| `string` `enlace` Enlace al artículo|
|`{{article.imagen}}`| `string` `enlace` Imagen principal del artículo definida en su creación |


## Utilizar un componente blog

```css
{{"nombre componente" | get_blog: "nombre componente"}}
```
#### Ejemplo
```css
{{"blog_home" | get_blog: "blog_home"}}
```