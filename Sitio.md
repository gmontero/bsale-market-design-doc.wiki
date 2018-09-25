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

## Google Tag Manager

Se deben crear 2 componentes, uno que se paga dentro de `<head>` y otro para el pegar dentro de `<body>`


### TagManager-Head (julio - 2018)

``` js
{%if site.track_manager_id.size > 0 %}
<!-- Google Tag Manager -->
<script>(function(w,d,s,l,i){w[l]=w[l]||[];w[l].push({'gtm.start':
new Date().getTime(),event:'gtm.js'});var f=d.getElementsByTagName(s)[0],
j=d.createElement(s),dl=l!='dataLayer'?'&l='+l:'';j.async=true;j.src=
'https://www.googletagmanager.com/gtm.js?id='+i+dl;f.parentNode.insertBefore(j,f);
})(window,document,'script','dataLayer','{{site.track_manager_id | upcase | strip}}');</script>
<!-- End Google Tag Manager -->
{%else%}
<!-- no tiene codigo tag manager -->
{%endif%}
```

Para insertarlo en `head`

```html
{{ 'TagManager-Head' | get_component }}
```

### TagManager-Body

```html
{%if site.track_manager_id.size > 0 %}
<!-- Google Tag Manager (noscript) -->
<noscript><iframe src="https://www.googletagmanager.com/ns.html?id={{site.track_manager_id | upcase | strip}}"
height="0" width="0" style="display:none;visibility:hidden"></iframe></noscript>
<!-- End Google Tag Manager (noscript) -->
{%else%}
<script>console.log('no tiene codigo tag manager EJEMPLO = "GTM-WMNXPGP"');</script>
<!-- 
no tiene codigo tag manager EJEMPLO = "GTM-WMNXPGP" 
-->
{%endif%}
```

Para insertarlo en `body`

```html
{{ 'TagManager-Body' | get_component }}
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

