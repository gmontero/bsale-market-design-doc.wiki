Para cargar el robots en tu ecommerce desde ir al menú `diseño` > `archivo` y crear un archivo llamado **robots.txt** en dicho archivo debes pegar el siguiente código. 
```
{% if canonical_url contains 'bsalemarket' %}
    User-agent: *  
    Disallow: /
{%else%}
    # @Bsale {{'today'| date: '%Y'}}
    # Agentes 1 
    User-agent: Googlebot
    User-agent: Bingbot
    User-agent: Applebot
    
    Allow: /$
    Allow: /product/*
    Allow: /collection/*
    Allow: /brand/*
    Allow: /sheet/*
    Allow: /article/*
    Allow: /blog
    Allow: /robots.txt
    Allow: /sitemap.xml
    Disallow: /
    
    # Resto de agentes sólo el home
    User-agent: *
    Crawl-delay:120
    Allow: /$
    Disallow: /

    # Sitemap
    Sitemap: {{canonical_url}}/sitemap.xml
{% endif %}
```