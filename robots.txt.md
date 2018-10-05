## En BETA

El **robot.txt** es una archivo que le permite a tu sitio indicarle a google y otros buscadores que paginas puede indexar desde tu sitio. 

### Robot por defecto de Bsale


```ruby
# @Bsale 2018

# Todos los agentes
User-agent: *  

# Tiempo de acceso cada 60 seg //no lo considera google bot  
Crawl-delay: 60

# Bloquea todo, para evitar directorios anteriores  

Disallow: /*

# permite index

Allow: /$

# Permitidos SOLO desde estos directorios elementos hijos 
# ej product/nombre, bloquea product
# las busquedas no se muestran ya que son particulares por usuario y no deben quedar vinculadas a google 

Allow: /product/*
Allow: /brand/*
Allow: /collection/*
Allow: /article/*
Allow: /form/*
Allow: /sheet/*
Allow: /sitemap*
Allow: /robots.txt

# Direccion del sitemap (el sitemap de genera automatico, no se puede editar)

Sitemap: {{canonical_url}}/sitemap.xml

```

<a href="https://raw.githubusercontent.com/gmontero/bsale-market-design-doc/master/robots/robots.txt" target="_blank"> Descargar aquí</a>