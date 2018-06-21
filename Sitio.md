Cada sitio tiene variables generales que puedes se llamadas para generar algunas funcionalidades o construir estructuras SEO

## Logo

**{{ site.logo }}**

Ej.:
```html
<a href="/">
   <img src="{{ site.logo }}" alt="{{ site.name }}" />
</a>
```

# Favicon
**{{ site.favicon }}**

Ej.:
```html
<link rel="icon" type="image/png" href="{{ site.favicon }}" />
```
## Descripciones
* {{ collection.description }}
* {{ product.description}}
* {{ site.description }}

Ej.:

```html
<meta name="description" content="{{ site.description }}" />
```

## Redes Sociales
**{{ site.social_networks }}**

Ej.:

```html
<ul class="nav nav-bar">
   {% for rrss in site.social_networks %}
   {% assign social_network = element[1] %}
      <li>
         <a href="{{ rrss.value }}">
            {{ rrss.title }}
         </a>
      </li>
   {% endfor %}
</ul>
```

## Numeros de Contacto

**{{ site.contact_numbers }}**

Ej.:

```html
	<ul>
	{% for tel in site.contact_numbers %}
		<li>{{tel}}</li>
	{% endfor %}
	</ul>
```

## Dirección de la Tienda

**{{ site.shop_address }}**

Ej.:

```html
<address>{{ site.shop_address }}</address>
```

## ID Google Analytics

	**{{ site.google_analytics_id }}**

	Ej.:

```html
	<script type="text/javscript"> var ga_id = '{{ site.google_analytics_id }}';</script>
```
	
## TrackManager ID

	**{{ site.track_manager_id }}**

## Facebook Pixel ID
	**{{ site.facebook_pixel_id }}**


## Metadata
 
[ Metadata ]

