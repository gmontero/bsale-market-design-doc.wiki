Cada sitio tiene variables generales que puedes se llamadas para generar algunas funcionalidades o construir estructuras SEO

## Logo

**{{ site.logo }}**

Ej.:
```html
<a href="/">
   <img src="{{ site.logo | image_url }}" alt="{{ site.name }}"  title="{{ site.name }}"/>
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
## Moneda
`{{site.currency}}`

| código | descripción |
| ------ | ----------- |
| `{{site.currency.name}}` | nombre de la moneda. ej: `peso chileno` |
| `{{site.currency.symbol}}` | simbolo. ej: `$` `S/` | 
| `{{site.currency.decimals}}` | numero de decimales | 
| `{{site.currency.isoCode}}` | nombre de la moneda. ej: `CLP`, `PEN` , `USD`| 
| `{{site.currency.round}}` | `boolean` **true** o **false** | 

## Pais
| código | descripción |
| ------ | ----------- |
| `{{site.country}}` | nombre del pais. ej: `Chile`, `Perú` |

## Redes Sociales
`{{ site.social_networks }}`

* [[Agregar tus redes sociales]]
* [[compartir en redes sociales]]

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
	


## Metadata
 
[[ Metadata ]]

