En Bsale existe 2 formas de ímplementar los  Slider o Carruseles 

## Slider nuevo, sólo templates nuevos

Junto con el lanzamiento de campañas se reestructuró el slider para permitir agregar imágenes mobile, descripciones y una gestión dinámica 
Para esto se cambió el selector por `tag`, para que un slider aparezca en el home es necesario asignarle un **tag** 

```js
{{ "tag" | new_get_slider: "componente del slider" }}
```

### Componente 
```django
<!-- version 27 diciembre 2019 -->
<div data-bs='slider'class="owl-carousel bs-owl-compact owl-theme" data-info='{{ slider.options }}'>
    {% for slide in slider.slides %}
        <!-- descripcion -->
        {% if slide.descripction != "" %}
             {% assign title = slide.descripction %}
        {%else %}
             {% assign title = slide.url | replace:canonical_url, "" | replace:"/collection/" ,"" | replace:"/product/" ,""  | replace:"/brand/" ,""  | replace:"-" ," " | replace:"/" ," " %}
        {% endif %}
        
        <!-- imagen -->
        {% capture imgSource %}
            {% if slide.imageMobileUrl.size > 0  and slide.imageUrl.size > 0 %}
                <!--tiene desktop y mobile -->
                <picture>
                    <source media="(min-width: 1201px)" srcset="{{ slide.imageUrl | image_url: 'O' }}">
                    <source media="(min-width: 801px)"  srcset="{{ slide.imageUrl | image_url: 'X' }}">
                    <source media="(min-width: 768px)"  srcset="{{ slide.imageUrl | image_url: 'L' }}">
                    <source media="(min-width: 401px)"  srcset="{{ slide.imageMobileUrl | image_url: 'L' }}">
                    <source media="(min-width: 241px)"  srcset="{{ slide.imageMobileUrl | image_url: 'M' }}">
                    <source media="(min-width: 101px)"  srcset="{{ slide.imageMobileUrl | image_url: 'S' }}">
                    <source srcset="{{ slide.imageMobileUrl | image_url: 'T' }}">
                    <img loading="lazy" title="{{title}}" alt="{{title}}" src="{{ slide.imageUrl | image_url: 'T' }}">
                </picture>
            {% elsif slide.imageMobileUrl.size > 0 %}
                <!--tiene sólo mobile -->
                <picture>
                    <source media="(min-width: 1201px)" srcset="{{ slide.imageMobileUrl | image_url: 'O' }}">
                    <source media="(min-width: 801px)"  srcset="{{ slide.imageMobileUrl | image_url: 'X' }}">
                    <source media="(min-width: 401px)"  srcset="{{ slide.imageMobileUrl | image_url: 'L' }}">
                    <source media="(min-width: 241px)"  srcset="{{ slide.imageMobileUrl | image_url: 'M' }}">
                    <source media="(min-width: 101px)"  srcset="{{ slide.imageMobileUrl | image_url: 'S' }}">
                    <source srcset="{{ slide.imageMobileUrl | image_url: 'T' }}">
                    <img loading="lazy" title="{{title}}" alt="{{title}}" src="{{ slide.imageUrl | image_url: 'T' }}">
                </picture>
            {% elsif slide.imageUrl.size > 0 %}
                <!--tiene sólo desktop -->
                <picture>
                    <source media="(min-width: 1201px)" srcset="{{ slide.imageUrl | image_url: 'O' }}">
                    <source media="(min-width: 801px)"  srcset="{{ slide.imageUrl | image_url: 'X' }}">
                    <source media="(min-width: 401px)"  srcset="{{ slide.imageUrl | image_url: 'L' }}">
                    <source media="(min-width: 241px)"  srcset="{{ slide.imageUrl | image_url: 'M' }}">
                    <source media="(min-width: 101px)"  srcset="{{ slide.imageUrl | image_url: 'S' }}">
                    <source srcset="{{ slide.imageUrl | image_url: 'T' }}">
                    <img loading="lazy" title="{{title}}" alt="{{title}}" src="{{ slide.imageUrl | image_url: 'T' }}">
                </picture>
            {% endif %}
        {% endcapture %}
        
        <!-- agrega enlace -->
        {%if slide.imageUrl.size > 0 %}
            <a href="{{slide.imageUrl}}" title="{{title}}">{{imgSource}}</a>
        {% else %}
            {{imgSource}}
        {% endif %}
        
    {% endfor %}
</div>
```

### Variantes

| nueva variable               | descripción                    |
| ---------------------------- | ------------------------------ |
| `{{ slider.options }}`       | `json` opciones del slider para inicializarlo mediante `js`| 
| `{{ slider.slide }}`         | `array` contiene todos los slide del slider (carrusel) |
| `{{ slide.id }}`             |   id del slide                 |
| `{{ slide.imageUrl }}`       | url imagen desktop             |
| `{{ slide.imageMobileUrl }}` | url imagen mobile              |
| `{{ slide.description }}`    | descripción / título del slide |
| `{{ slide.itemUrl }}`        | url de destino del slide       |





## Slider antiguo 

```django
{{ 'Nombre del Carrusel' | get_slider: 'nombre del componente' }}
```

| variable | descripción |
| -------- | ----------- |
| `{{slider.slides}}` | slides del el slider contiene imágenes, enlaces y descripciones de cada slide |
| `{{slider.options}}`| `json` opciones del slider para inicializarlo mediante `js`| 


```django
{% for slide in slides %}
   {{ slide.id }}
   {{ slide.item_url }}
   {{ slide.url }}
   {{ slide.is_video }}
{% endfor %}
```

| viejas | nueva variable | descripción |
| ------ | -------------- | ----------- |
| `{{ slide.id }}`       | `{{ slide.id }}`             |   id del slide                 |
| `{{ slide.item_url }}` | `{{ slide.imageUrl }}`       | url imagen desktop             |
|                        | `{{ slide.imageMobileUrl }}` | url imagen mobile              |
|                        | `{{ slide.description }}`    | descripción / título del slide |
| `{{ slide.url }}`      | `{{ slide.itemUrl }}`        | url de destino del slide       |


### templates antiguos

```django
<div id="slider-{{ slider.id }}" 
     class="owl-carousel owl-theme c-standard-slider"
     data-name="{{ slider.name }}" 
     data-description="{{ slider.description }}">
     {% for slide in slider.slides %}
         {% if slide.is_video %}
         {% else %}
             <div class="c-standard-slider__item--image">
                 {% if slide.url != '' %}
                     <a href="{{slide.url}}">
                         <img src="{{ slide.item_url }}" class="img-responsive" /> 
                     </a>
                 {% else %}
                     <img src="{{ slide.item_url }}" class="img-responsive" />
                 {% endif %}
             </div>
       {% endif %}
   {% endfor %}
</div>
<script type="text/javascript">
   $(document).ready(function(){
      $("#slider-{{ slider.id }}").owlCarousel({{ slider.options }});
   });
</script>
```
***
Si el ocurren problemas en la implementación del slider/carrusel puedes crear un componente con el siguente código y llamarlo como:
```django
{{'nombre slider' | get_slider: "nombre del componente"}}
```
```django
<div id="slider-{{ slider.id }}" 
     class="owl-carousel owl-theme c-standard-slider owl-fix"
     data-name="{{ slider.name }}" 
     data-description="{{ slider.description }}">
    {% for slide in slider.slides %}
        {% if slide.is_video %}
            <div class="item-video">
                <a class="owl-video" href="{{slide.item_url}}">
                </a>
            </div>
        {% else %}
            <div class="item">
                {% if slide.url != '' %}
                    <a href="{{slide.url}}">
                        <img src="{{ slide.item_url }}" /> 
                    </a>
                {% else %}
                    <img src="{{ slide.item_url }}" />
                {% endif %}
            </div>
        {% endif %}
   {% endfor %}
</div>

<script>
    $(document).ready(function(){
        var config = {{ slider.options }};
        var y = 2;
        function x(e) {
            var container = $(e.target).find(".owl-stage").width();
            var items = $(e.target).find('.owl-item');
            var width = (container/items.length) + 'px';
            
            items.each(function(){
                $(this).removeAttr('style').css({'min-width': width, 'max-width': width });
            });
        }
        function stopVideo(e){
            $(e.target).find('iframe').remove();
        }
        config.onInitialized = x
        config.onResized = x
        config.onTranslate = stopVideo
        // aqui
        $("#slider-{{ slider.id }}").owlCarousel(
            config
        );
    });
</script>
<style>
    .owl-fix .owl-stage{
        display:flex;
    }
    .owl-fix .owl-stage .item{
        height:100%;
    }
    .owl-fix .owl-stage .owl-video,
    .owl-fix .owl-stage .item-video,
    .owl-fix .owl-stage .item-video iframe{
        height:100%;
        width:100%;
    }
</style>
```


