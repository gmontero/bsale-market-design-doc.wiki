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
**{{ site.social_networks }}**

Ej.:

```html
<ul>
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

Con iconos [font awesome](https://fontawesome.com/v4.7.0/)

```html
<ul>
   {% for rrss in site.social_networks %}
   {% assign social_network = element[1] %}
      <li>
         <a href="{{ rrss.value }}">
            <i class="fa fa-{{ rrss.title }}" aria-hidden="true"></i>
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
	

## Facebook Pixel ID

Se debe crear un componente facebook_pixel y pegar el siguiente fragmento de código:

```html
{% if site.facebook_pixel_id.size > 0 %}
<script>
  !function(f,b,e,v,n,t,s)
  {if(f.fbq)return;n=f.fbq=function(){n.callMethod?
  n.callMethod.apply(n,arguments):n.queue.push(arguments)};
  if(!f._fbq)f._fbq=n;n.push=n;n.loaded=!0;n.version='2.0';
  n.queue=[];t=b.createElement(e);t.async=!0;
  t.src=v;s=b.getElementsByTagName(e)[0];
  s.parentNode.insertBefore(t,s)}(window, document,'script',
  'https://connect.facebook.net/en_US/fbevents.js');
  fbq('init', '{{ site.facebook_pixel_id }}');
  fbq('track', 'PageView');
</script>
<noscript><img height="1" width="1" style="display:none"
  src="https://www.facebook.com/tr?id={{ site.facebook_pixel_id }}&ev=PageView&noscript=1"
/></noscript>
{% endif %}
```

Este componente debe estar presente en todas las páginas que se desee guardar registro.


## Metadata
 
[[ Metadata ]]

