<sub><sup>[[Home]] > [[Componente]] > [[Componentes SEO]] > Google Tag Manager</sup></sub>

Se deben crear 2 componentes, uno que se paga dentro de [[Componente HEAD]] y otro para el pegar dentro de [[Componente BODY]]


### tagmanager_head (agosto- 2018)

``` js
{%if site.track_manager_id.size > 0 %}
<script>(function(w,d,s,l,i){w[l]=w[l]||[];w[l].push({'gtm.start':
new Date().getTime(),event:'gtm.js'});var f=d.getElementsByTagName(s)[0],
j=d.createElement(s),dl=l!='dataLayer'?'&l='+l:'';j.async=true;j.src=
'https://www.googletagmanager.com/gtm.js?id='+i+dl;f.parentNode.insertBefore(j,f);
})(window,document,'script','dataLayer','{{site.track_manager_id | upcase | strip}}');</script>
{%else%}
<script>console.warn('%cBsale:','padding:3px;color:#fff;background-color:#ff6815','No tiene código Tag Manager')</script>
{%endif%}
```

Para insertarlo en [[Componente HEAD]]

```html
{{ 'tagmanager_head' | get_component }}
```

### tagmanager_body

```html
{%if site.track_manager_id.size > 0 %}
<noscript><iframe src="https://www.googletagmanager.com/ns.html?id={{site.track_manager_id | upcase | strip}}"
height="0" width="0" style="display:none;visibility:hidden"></iframe></noscript>
{%endif%}
```

Para insertarlo en [[Componente BODY]]

```html
{{ 'tagmanager_body' | get_component }}
```