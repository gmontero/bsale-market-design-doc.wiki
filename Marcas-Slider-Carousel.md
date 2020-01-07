| variable | valor | 
| -------- | ----- |
| `{{brand_list}}`|`object` lista de marcas en el ecommerce <sup>1</sup> |
| `{{brand.br_count}}` | `number` cantidad de marcas | 
| `{{brand.br_url_logo}}`| `string`  url logo de la marca | 
| `{{brand.link}}`| `string` url colección de la marca | 
| `{{brand.br_name}}` | `string` nombre de la marca | 

> 1. para qué una marca aparezca en la lista necesita que exista al menos un producto de dicha marca en el ecommerce 

## Componente template antiguos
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

## Método de llamado

Llamar con `get_brands` de esta forma

```js
{{'nombre componente' | get_brands }}
```