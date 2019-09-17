Cada sitio tiene variables generales que puedes se llamadas para generar algunas funcionalidades o construir estructuras SEO


| codigó | descripción |
| ------ | ----------- |
| `{{site.name}}` | Nombre de la pagina |
| `{{site.url}}` | Dirección `url` del sitio `nombrepagina.com`|
| `{{canonical_url}}` | Dirección `url` del sitio `https://nombrepagina.com/` |
| `{{ site.logo }}` | enlace de la imagen del [logo](#Logo) |
| `{{ site.favicon }}` | enlace de la imagen del [favicon](#favicon) |
| `{{ site.description }}` | descripción del sitio |
| `{{ site.contact_numbers }}` | `array` números de teléfono |
| `{{ site.currency }}` | `array` configuración de [moneda](#Moneda) |
| `{{ site.shop_address }}` | dirección de la tienda |
| `{{ site.social_networks }}` | `array` [redes sociales](#Redes_Sociales)

## Logo

Ej.:
```html
<a href="/">
   <img src="{{ site.logo | image_url }}" alt="{{ site.name }}"  title="{{ site.name }}"/>
</a>
```

## Favicon

Ej.:
```html
<link rel="icon" type="image/png" href="{{ site.favicon }}" />
```

## Moneda
`{{site.currency}}`

| código | descripción | Configurable | 
| ------ | ----------- | --------- |
| `{{site.currency.name}}` | nombre de la moneda. ej: `peso chileno` | configuración de moneda | 
| `{{site.currency.symbol}}` | simbolo. ej: `$` `S/` |  configuración de moneda |
| `{{site.currency.decimals}}` | numero de decimales |  configuración de moneda |
| `{{site.currency.isoCode}}` | nombre de la moneda. ej: `CLP`, `PEN` , `USD`|  configuración de moneda |
| `{{site.currency.round}}` | `boolean` **true** o **false** | configuración de moneda | 
| `{{site.currency.decimalSeparator}}`| carácter de separador decimal: `,`,`.` | no editable*|
| `{{site.currency.thousandSeparator}}`| carácter de separador de miles: `.`,`,`| no editable* |

> (*) según país de la empresa

## Pais (beta)
| código | descripción |
| ------ | ----------- |
| `{{site.country}}` | nombre del pais*: `Chile`, `Perú` |
| `{{site.countryIso}}` | sigla ISO del país*: `cl`, `pe` |

> (*) según país de la empresa

## Redes Sociales
`{{ site.social_networks }}`

* [[Agregar tus redes sociales]]
* [[compartir en redes sociales]]

## Números de Contacto

`{{ site.contact_numbers }}`

```django

	{% for tel in site.contact_numbers %}
		{{tel}}
	{% endfor %}
	
```


## ID Google Analytics

	**{{ site.google_analytics_id }}**

	Ej.:

```html
	<script type="text/javscript"> var ga_id = '{{ site.google_analytics_id }}';</script>
```
	


## También te puede interesar
 
* [[ Metadata ]]
* [[ Google Tag Manager ]]
* [[ Facebook pixel (beta) | facebook pixel ]]

