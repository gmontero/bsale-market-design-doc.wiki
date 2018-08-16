url: /blog

Corresponde al conjunto de artículos habilitados para desplegarse como blog


## Variables Liquid 

***

## Articles:
Corresponde al grupo/arreglo de artículos.

Se utiliza "for". Ejemplo:
```

{% for article in articles%}
     {{article.title}}
     {{article.content}}
     {{article.modify_date}}
     {{article.link}}
     {{article.created}}
     {{article.imagen}}
{% endfor%}

```


***

## Link:
Corresponde a url de la blog(/blog)..

Se utiliza:

```

{{link}}

```

***

## Total_Page:
Corresponde a la cantidad de páginas que se imprimirán.

Se utiliza:

```

{{total_page}}

```

***

## Total_item:
Corresponde a la cantidad de artículos existentes en el blog.

Se utiliza:

```

{{total_item}}

```

***

## Item_per_page:
Corresponde a la cantidad de artículos que se muestran por página.

Se utiliza:

```

{{item_per_page}}

```

## Utilizar un componente blog

```css
{{"nombre componente" | get_blog: "nombre componente"}}
```
#### Ejemplo
```css
{{"blog_home" | get_blog: "blog_home"}}
```