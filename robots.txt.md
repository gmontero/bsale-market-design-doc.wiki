Para cargar el robots en tu ecommerce desde ir al menú `diseño` > `archivo` y crear un archivo llamado **robots.txt** en dicho archivo debes pegar el siguiente código. 
```
{% if canonical_url contains "bsalemarket" %}
    User-agent: *
    Disallow: /*
{%else%}
    # @Bsale {{'today'| date: '%Y'}}
    
    # Todos los agentes
    User-agent: *  
    
    # Tiempo de acceso cada 60 seg //no lo considera google bot  
    Crawl-delay: 60
    
    # Bloquea todo, para evitar directorios anteriores  
    
    Disallow: /*?
    
    # permite index
    
    Allow: /$
    
    # Permitidos SOLO desde estos directorios elementos hijos 
    # ej en url /product/nombre bloquea /product y permite /product/nombre
    # las busquedas no se muestran ya que son particulares por usuario y no deben quedar vinculadas a google 
    
    Allow: /product/*
    Allow: /brand/*
    Allow: /collection/*
    Allow: /article/*
    Allow: /form/*
    Allow: /sheet/*
    Allow: /sitemap.xml
    Allow: /robots.txt
    
    # Direccion del sitemap (el sitemap de genera automatico, no se puede editar)
    
    Sitemap: {{canonical_url}}/sitemap.xml
{%endif%}

```

<a href="https://raw.githubusercontent.com/gmontero/bsale-market-design-doc/master/robots/robots.txt" target="_blank"> Descargar aquí</a>