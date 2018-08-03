<sub><sup>[[Home]] > [[Componente]] > [[Componentes SEO]] > Metadata</sup></sub>

Este componente debe ponerlo dentro del [[Componente Head]], en el están todas las descripciones necesarias para que tu sitio sea encontrado por **google** y compartido en **redes sociales**.

```html
<meta name="theme-color" content="#c4c4c4"><!-- color de barra de chrome, por defecto gris-->

{% assign twitter_user = 'name' | site %}{% for rrss in site.social_networks %}{% if rrss.value contains 'https://twitter.com/' %}{% assign twitter_user = rrss.value | replace: 'https://twitter.com/', '@' %}{%elsif rrss.value contains 'http://twitter.com/' %}{% assign twitter_user = rrss.value | replace: 'http://twitter.com/', '@' %}{% endif %}{% endfor %}
{% capture collection_description %}{{title}}: {%for product in collection%}{{product.tg_display_name}}{% if forloop.last%}.{%else%}, {%endif%}{%endfor%}{%endcapture%}
{% capture site_description %}{%if site.description.size > 0%}{{site.description}}{%elsif site.contact_numbers.size > 0 or site.shop_address.size > 0 %}{{'name' | site}} {{site.shop_address}} {% for tel in site.contact_numbers %}{{tel}}{%unless forloop.last%} - {%endunless%}{%endfor%}{%else%}{{'name'|site}}{%endif%}{%endcapture%}

<!-- favicon-->
    <link rel="icon" type="image/png" sizes="32x32"     href="{{site.favicon | image_url}}">
    <link rel="icon" type="image/png" sizes="16x16"     href="{{site.favicon | image_url}}">
    <link rel="icon" type="image/png" sizes="96x96"     href="{{site.favicon | image_url}}">
    <link rel="icon" type="image/png" sizes="196x196"   href="{{site.favicon | image_url}}">
    <link rel="apple-touch-icon"      sizes="120x120"   href="{{site.favicon | image_url}}">
    <link rel="apple-touch-icon"      sizes="180x180"   href="{{site.favicon | image_url}}">
    <link rel="apple-touch-icon"      sizes="152x152"   href="{{site.favicon | image_url}}">
    <link rel="apple-touch-icon"      sizes="167x167"   href="{{site.favicon | image_url}}">
<!--meta generico -->
    <meta charset="utf-8"/>
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <meta name="twitter:card" content="summary">
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="autor" content="Imaginex" />
    <meta name="generator" content="BsaleMarket" />
    <meta property="og:site_name" content="{%if current_url contains 'https://' %}https://{%else%}http://{%endif%}{{ 'url' | site}}" />
    <meta name="twitter:site" content="{{twitter_user}}">
<!-- end meta generico -->
{%if current_url contains 'product/' %}
    <!-- meta producto-->
    
        <meta property="og:type" content="product">
        <title>{{product.title}} | {{ 'name' | site }}</title>
        <meta name="twitter:title" content="{{product.title}}"/>
        <meta property="og:title" content="{{product.title}}"/>
        <!--url-->
        <link rel="canonical" href="{%if current_url contains 'https://' %}https://{%else%}http://{%endif%}{{ 'url' | site}}{{product.link}}"/>
        <meta property="og:url" content="{%if current_url contains 'https://' %}https://{%else%}http://{%endif%}{{ 'url' | site}}{{product.link}}">
        <meta name="robots" content="index, follow" />
        <!--description-->
        <meta name="description" content="{%if product.description.size > 0 %}{% if product.description.size > 250 %}{{product.description | strip_html | truncate: 250, "..."  }}{% else %}{{product.description | strip_html}}{% endif %}{%else%}{{product.title}}{%endif%}">
        <meta name="twitter:description" content="{%if product.description.size > 0 %}{% if product.description.size > 250 %}{{product.description | strip_html | truncate: 250, "..."  }}{% else %}{{product.description | strip_html}}{% endif %}{%else%}{{product.title}}{%endif%}">
        <meta property="og:description" content="{%if product.description.size > 0 %}{% if product.description.size > 250 %}{{product.description | strip_html | truncate: 250, "..."  }}{% else %}{{product.description | strip_html}}{% endif %}{%else%}{{product.title}}{%endif%}">
        <!--img-->
        <meta name="twitter:image" content="{{product.tg_url_image | image_url}}">
        <meta property="og:image" content="{{product.tg_url_image | image_url}}">
        
    <!-- end meta producto -->
{%elsif current_url contains '/article/' %}
    <!-- meta articulo -->
    
        <meta property="og:type" content="article">
        <title>{{title}} | {{ 'name' | site }}</title>
        <meta name="twitter:title" content="{{title}}"/>
        <meta property="og:title" content="{{title}}"/>
        <!--url-->
        <link rel="canonical" href="{%if current_url contains 'https://' %}https://{%else%}http://{%endif%}{{ 'url' | site}}{{article.link}}">
        <meta property="og:url" content="{%if current_url contains 'https://' %}https://{%else%}http://{%endif%}{{ 'url' | site}}{{article.link}}">
        <meta name="robots" content="index, follow" />
        <!--description-->
        <meta name="description" content="{% if article.content.size > 250 %}{{article.content | strip_html | truncate: 250, "..."  }}{% else %}{{article.content | strip_html}}{% endif %}">
        <meta name="twitter:description" content="{% if article.content.size > 250 %}{{article.content | strip_html | truncate: 250, "..."  }}{% else %}{{article.content | strip_html}}{% endif %}">
        <meta property="og:description" content="{% if article.content.size > 250 %}{{article.content | strip_html | truncate: 250, "..."  }}{% else %}{{article.content | strip_html}}{% endif %}">
        <!-- img -->
        <meta name="twitter:image" content="{% if article.image.size > 0%}{{article.image | image_url}}{%else%}{{site.logo}}{%endif%}">
        <meta property="og:image" content="{% if article.image.size > 0%}{{article.image | image_url}}{%else%}{{site.logo}}{%endif%}">
        
    <!-- end meta articulo -->
{%elsif current_url contains '/brand/' or current_url contains '/collection/' or current_url contains '/search?search_text=' %}
    <!-- meta brand, collection, search -->
        <meta property="og:type" content="website">
        {% if current_url contains '/search?search_text=' %}
            <title>Busqueda: {{title}} | {{ 'name' | site }}</title>
            <meta name="twitter:title" content="Busqueda: {{title}}"/>
            <meta property="og:title" content="Busqueda: {{title}}"/>
        {% else %}
            <title>{{title}} | {{ 'name' | site }}</title>
            <meta name="twitter:title" content="{{title}}"/>
            <meta property="og:title" content="{{title}}"/>
        {% endif %}
        <!--url-->
        <link rel="canonical" href="{%if current_url contains 'https://' %}https://{%else%}http://{%endif%}{{ 'url' | site}}{{link}}">
        <meta property="og:url" content="{%if current_url contains 'https://' %}https://{%else%}http://{%endif%}{{ 'url' | site}}{{link}}">
        <meta name="robots" content="index, follow" />
        <!--description-->
        <meta name="description" content="{%if collection.description.size > 0%} {{collection.description}}{%else%}{% if collection_description.size > 250%}{{collection_description | strip_html | truncate: 250, "..."}}{%else%}{{collection_description}}{%endif%}{%endif%}">
        <meta property="og:description" content="{%if collection.description.size > 0%} {{collection.description}}{%else%}{% if collection_description.size > 250%}{{collection_description | strip_html | truncate: 250, "..."}}{%else%}{{collection_description}}{%endif%}{%endif%}">
        <meta name="twitter:description" content="{%if collection.description.size > 0%} {{collection.description}}{%else%}{% if collection_description.size > 250%}{{collection_description | strip_html | truncate: 250, "..."}}{%else%}{{collection_description}}{%endif%}{%endif%}" >
        <!-- image -->
        {% for col in collection %}
            <meta property="og:image" content="{{col.tg_url_image | image_url : 'L'}}"/>
            <meta name="twitter:image" content="{{col.tg_url_image | image_url : 'L'}}"/>
        {%endfor%}
    <!-- end meta brand, collection, search  -->

{%elsif current_url contains '/form/' %}
    <!-- meta formulario -->
        <meta property="og:type" content="website">
        <title>{{title}} | {{ 'name' | site }}</title>
        <meta name="twitter:title" content="{{title}}"/>
        <meta property="og:title" content="{{title}}"/>
        <!--url-->
        <link rel="canonical" href="{%if current_url contains 'https://' %}https://{%else%}http://{%endif%}{{ 'url' | site}}{{link}}">
        <meta property="og:url" content="{%if current_url contains 'https://' %}https://{%else%}http://{%endif%}{{ 'url' | site}}{{link}}">
        <meta name="robots" content="index, follow" />
        <!--description-->
        <meta name="description" content="{{title}}">
        <meta name="twitter:description" content="{{title}}">
        <meta property="og:description" content="{{title}}">
        <!-- img -->
        <meta name="twitter:image" content="{{site.logo}}">
        <meta property="og:image" content="{{site.logo}}">
    <!-- end meta formulario -->
{%elsif current_url contains '/cart/' %}<!-- no funciona -->
    <!-- carro -->
        <meta name="robots" content="noindex, follow" />
        <meta property="og:type" content="website">
        <title>Carro ({{items}}) | {{ 'name' | site }}</title>
        <meta name="twitter:title" content="Carro ({{items}}) | {{ 'name' | site }}"/>
        <meta property="og:title" content="Carro ({{items}}) | {{ 'name' | site }}"/>
        <!-- description -->
        <meta name="description" content="Carro ({{items}}) | {{ 'name' | site }}">
        <meta name="twitter:description" content="Carro ({{items}}) | {{ 'name' | site }})">
        <meta property="og:description" content="Carro ({{items}}) | {{ 'name' | site }}">
        <!-- img -->
        <meta name="twitter:image" content="{{site.logo}}">
        <meta property="og:image" content="{{site.logo}}">
    <!-- carro -->
{%elsif current_url contains '/sheet/' %}
    <!-- sheet -->
        <meta property="og:type" content="website">
        <title>{{title}} | {{ 'name' | site }}</title>
        <meta name="twitter:title" content="{{title}}"/>
        <meta property="og:title" content="{{title}}"/>
        <!--url-->
        <link rel="canonical" href="{%if current_url contains 'https://' %}https://{%else%}http://{%endif%}{{ 'url' | site}}{{link}}">
        <meta property="og:url" content="{%if current_url contains 'https://' %}https://{%else%}http://{%endif%}{{ 'url' | site}}{{link}}">
        <meta name="robots" content="index, follow" />
        <!--description-->
        <meta name="description" content="{{title}} {{site.description}}">
        <meta name="twitter:description" content="{{title}} {{site.description}}">
        <meta property="og:description" content=" {{title}} {{site.description}}">
        <!-- img -->
        <meta name="twitter:image" content="{{site.logo}}">
        <meta property="og:image" content="{{site.logo}}">
    <!-- sheet -->
{%else%}
<!-- meta home -->
        <meta property="og:type" content="website">
        <title>{{ 'name' | site }} </title>
        <meta name="twitter:title" content="{{ 'name' | site }}"/>
        <meta property="og:title" content="{{ 'name' | site }}"/>
        <!--url-->
        <link rel="canonical" href="{%if current_url contains 'https://' %}https://{%else%}http://{%endif%}{{ 'url' | site}}">
        <meta property="og:url" content="{%if current_url contains 'https://' %}https://{%else%}http://{%endif%}{{ 'url' | site}}">
        <meta name="robots" content="index, follow" />
        <!--description-->
        <meta name="description" content="{{site.description}}">
        <meta name="twitter:description" content="{{site.description}}">
        <meta property="og:description" content="{{site.description}}">
        <!-- img -->
        <meta name="twitter:image" content="{{site.logo}}">
        <meta property="og:image" content="{{site.logo}}">
<!-- end meta home -->
{%endif%}
```