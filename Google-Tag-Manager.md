<sub><sup>[[Home]] > [[Componente]] > [[Componentes SEO]] > Google Tag Manager</sup></sub>

Se deben crear 2 componentes, uno que se pega dentro de [[Componente HEAD]] y el otro dentro de [[Componente BODY]]

### tagmanager_head (template `v4` desde Mayo 2019) 


```html
{% if site.track_manager_id.size > 0 %}
 <script>
   (function(w,d,s,l,i){w[l]=w[l]||[];w[l].push({'gtm.start': new Date().getTime(),event:'gtm.js'});var f=d.getElementsByTagName(s)[0], j=d.createElement(s),dl=l!='dataLayer'?'&l='+l:'';j.async=true;j.src= 'https://www.googletagmanager.com/gtm.js?id='+i+dl;f.parentNode.insertBefore(j,f); })(window,document,'script','dataLayer','{{site.track_manager_id | upcase | strip}}');
</script>
{% endif %}
{% if site.google_analytics_id %}
    <!-- Global site tag (gtag.js) - Google Analytics -->
    <script async src="https://www.googletagmanager.com/gtag/js?id={{site.google_analytics_id}}"></script>
    <script>
        window.dataLayer = window.dataLayer || [];
        function gtag(){dataLayer.push(arguments);}
        gtag('js', new Date());
        gtag('config', '{{site.google_analytics_id}}');
    </script>
    <script>
        (function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){
        (i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),
        m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)
        })(window,document,'script','https://www.google-analytics.com/analytics.js','ga');
        ga('create', '{{site.google_analytics_id | upcase | strip}}', 'auto');
        ga('send', 'pageview');
    </script>
{% endif %}
```

### tagmanager_head (template `v3 o inferior` febrero - 2019)

``` js
{% if site.track_manager_id.size > 0 %}
<script>(function(w,d,s,l,i){w[l]=w[l]||[];w[l].push({'gtm.start':
new Date().getTime(),event:'gtm.js'});var f=d.getElementsByTagName(s)[0],
j=d.createElement(s),dl=l!='dataLayer'?'&l='+l:'';j.async=true;j.src=
'https://www.googletagmanager.com/gtm.js?id='+i+dl;f.parentNode.insertBefore(j,f);
})(window,document,'script','dataLayer','{{site.track_manager_id | upcase | strip}}');</script>
{% elsif site.google_analytics_id %}
    <script>
        console.warn('%cBsale:','padding:3px;color:#fff;background-color:#ff6815','No tiene código Tag Manager');
        (function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){
        (i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),
        m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)
        })(window,document,'script','https://www.google-analytics.com/analytics.js','ga');
        ga('create', '{{site.google_analytics_id | upcase | strip}}', 'auto');
        ga('send', 'pageview');
    </script>
{% else %}
    <script>console.warn('%cBsale:','padding:3px;color:#fff;background-color:#ff6815','No tiene código Tag Manager ni Google analytics')</script>
{% endif %}
```

Para insertarlo en [[Componente HEAD]]

```jinja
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