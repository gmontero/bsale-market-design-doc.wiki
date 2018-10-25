## Componente

```html
<div class=" owl-carousel home-brand">
   {% for brand in brand_list%}
      {% if brand.br_count > 0 %}
         {% if brand.br_url_logo %}
            <a class="item" href="{{brand.link}}" title="{{brand.br_name}}">
               
                  <img class="owl-lazy" 
                       data-src="{{ brand.br_url_logo | image_url: "T" }}" 
                       alt="{{brand.br_name}}">
               
            </a>
         {% endif %}
      {% endif %}
   {%endfor%}
</div>

<script>
$(document).ready(function(){
   $('.owl-carousel.home-brand').owlCarousel({
      navText: ["<i class='fa fa-chevron-left' aria-hidden='true'></i>",
                "<i class='fa fa-chevron-right' aria-hidden='true'></i>"],
      dots : false,
      lazyLoad: true,
      loop : true,
      margin : 10,
      responsiveClass : true,
      pagination: true,
      nav : true,
      autoplay: true,
      responsive : {
                     0 : {
                           items : 4,
                           nav : false
                         },
                   768 : {
                           items : 6,
                         },
                   992 : {
                           items : 8,
                         }
                    }
    });
});
</script>
```

## Metodo de llamado

Llamar con `get_brands` de esta forma

```js
{{'nombre componente' | get_brands }}
```