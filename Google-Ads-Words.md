

## Componente `Google Ads Words`

### Código del componente

Copia y pega este código dentro del componente Google Ads Words
```django
{% assign GoogleAdsCode = "" %}<!-- pon acá el código ej: AW-123456789 -->

{% if site.google_analytics_id.size > 0 %}
   <script>gtag('config', '{{GoogleAdsCode}}');</script>
{% else %}
   <script async src='https://www.googletagmanager.com/gtag/js?id={{GoogleAdsCode}}'></script>
   <script> 
      window.dataLayer = window.dataLayer || []; function gtag(){dataLayer.push(arguments);} 
      gtag('js', new Date()); 
      gtag('config','{{GoogleAdsCode}}'); 
  </script>
{% endif %}
```
## Componente `Conversión Google Ads`

