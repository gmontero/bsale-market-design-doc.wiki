<sub><sup>[[Home]] > [[Componentes]] > [[Componentes SEO]] > Google Tag Manager</sup></sub>

Se deben crear 2 componentes, uno que se paga dentro de [[Componente HEAD]] y otro para el pegar dentro de [[Componente BODY]]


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

Para insertarlo en [[Componente HEAD]]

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

Para insertarlo en [[Componente BODY]]

```html
{{ 'TagManager-Body' | get_component }}
```