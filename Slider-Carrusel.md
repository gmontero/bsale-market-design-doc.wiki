> **Para slider de otro tipo ver:**
> * [[ Página de Producto | Producto Slider Carrusel ]]
> * [[ Marcas | Marcas Slider Carousel ]]
> * [[ Productos | Colección Slider Carrusel ]]

# Slider nuevo, sólo templates nuevos

Junto con el lanzamiento de campañas se reestructuró el slider para permitir agregar imágenes mobile, descripciones y una gestión dinámica 
Para esto se cambió el selector por `tag`, para que un slider aparezca en el home es necesario asignarle un **tag**

## Nuevas funciones 
1. Permite carga de imagen mobile y desktop por slide(diapositiva).
2. Permite agregar descripción a la imagen para mejorar `SEO`.
3. Implementación de **tag** para dinamizar la administración de los slider(carruseles). Ahora sólo necesitas definir el tag que usará el slider sin necesidad de editar el componente dentro del cual se cargará 

### Limitantes
No se pueden ocultar diapositivas en su versión mobile o escritorio, si necesitas cargas slider(carruseles) diferentes para cada versión del sitio debes cargar dos componentes y ocultar mediante css según dimensión de la pantalla 

## Componente 
```django
<section data-bs='slider' data-info='{% if slider.options.size > 2 %}
                                        {{ slider.options | replace_first: '"' , '"lazyLoad":true,"'}}
                                     {%else%}
                                        {"items":1,"lazyLoad":true, "loop": true, "nav":true}
                                     {% endif %}' 
                                     class="owl-carousel bs-owl-compact owl-theme">
    {% for slide in slider.slides %}
        
        {% if slide.description != "" %}
            {% assign title = slide.description %}
        {% elsif slide.itemUrl != "" %}
            {% assign title = slide.itemUrl | replace:canonical_url, "" | replace:"/collection/" ,"" | replace:"/product/" ,""  | replace:"/brand/" ,""  | replace:"-" ," " | replace:"/" ," " %}
        {% elsif slide.imageUrl.size > 0 %}
            {% assign title = slide.imageUrl | slice: 45 , slide.imageUrl.size | replace: ".jpg","" | replace: ".png","" | replace: ".gif","" | replace: "_"," " | replace: "-", " " %}
        {% elsif slide.imageMobileUrl.size > 0 %}
            {% assign title = slide.imageMobileUrl | slice: 45 , slide.imageMobileUrl.size | replace: ".jpg","" | replace: ".png","" | replace: ".gif","" | replace: "_"," " | replace: "-", " " %}
        {% endif %}
        
        
        {% capture imgSource %}
            <picture>
                {% if slide.imageMobileUrl.size > 0  and slide.imageUrl.size > 0 %}
                <!--tiene desktop y mobile -->
                    <source media="(min-width: 1201px)" data-srcset="{{ slide.imageUrl | image_url: 'O' }}">
                    <source media="(min-width: 801px)"  data-srcset="{{ slide.imageUrl | image_url: 'X' }}">
                    <source media="(min-width: 768px)"  data-srcset="{{ slide.imageUrl | image_url: 'L' }}">
                    <source media="(min-width: 401px)"  data-srcset="{{ slide.imageMobileUrl | image_url: 'L' }}">
                    <source media="(min-width: 241px)"  data-srcset="{{ slide.imageMobileUrl | image_url: 'M' }}">
                    <source media="(min-width: 101px)"  data-srcset="{{ slide.imageMobileUrl | image_url: 'S' }}">
                    <source media="(min-width: 0px)"    data-srcset="{{ slide.imageMobileUrl | image_url: 'T' }}">
                    <img class="owl-lazy" title="{{title}}" alt="{{title}}" src="{% if forloop.first%}{{ slide.imageUrl | image_url: 'T' }}{%else%}data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAQAAAC1HAwCAAAAC0lEQVR42mNkYAAAAAYAAjCB0C8AAAAASUVORK5CYII={%endif%}" data-src="{{ slide.imageUrl | image_url: 'L' }}">
                {% elsif slide.imageMobileUrl.size > 0 %}
                <!--tiene sólo mobile -->
                    <source media="(min-width: 1201px)" data-srcset="{{ slide.imageMobileUrl | image_url: 'O' }}">
                    <source media="(min-width: 801px)"  data-srcset="{{ slide.imageMobileUrl | image_url: 'X' }}">
                    <source media="(min-width: 401px)"  data-srcset="{{ slide.imageMobileUrl | image_url: 'L' }}">
                    <source media="(min-width: 241px)"  data-srcset="{{ slide.imageMobileUrl | image_url: 'M' }}">
                    <source media="(min-width: 101px)"  data-srcset="{{ slide.imageMobileUrl | image_url: 'S' }}">
                    <source media="(min-width: 0px)"    data-srcset="{{ slide.imageMobileUrl | image_url: 'T' }}">
                    <img class="owl-lazy" title="{{title}}" alt="{{title}}" src="{% if forloop.first%}{{ slide.imageMobileUrl | image_url: 'T' }}{%else%}data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAQAAAC1HAwCAAAAC0lEQVR42mNkYAAAAAYAAjCB0C8AAAAASUVORK5CYII={%endif%}" data-src="{{ slide.imageMobileUrl | image_url: 'L' }}">
                {% elsif slide.imageUrl.size > 0 %}
                <!--tiene sólo desktop -->
                    <source media="(min-width: 1201px)" data-srcset="{{ slide.imageUrl | image_url: 'O' }}">
                    <source media="(min-width: 801px)"  data-srcset="{{ slide.imageUrl | image_url: 'X' }}">
                    <source media="(min-width: 401px)"  data-srcset="{{ slide.imageUrl | image_url: 'L' }}">
                    <source media="(min-width: 241px)"  data-srcset="{{ slide.imageUrl | image_url: 'M' }}">
                    <source media="(min-width: 101px)"  data-srcset="{{ slide.imageUrl | image_url: 'S' }}">
                    <source media="(min-width: 0px)"    data-srcset="{{ slide.imageUrl | image_url: 'T' }}">
                    <img class="owl-lazy" title="{{title}}" alt="{{title}}" src="{% if forloop.first%}{{ slide.imageUrl | image_url: 'T' }}{%else%}data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAQAAAC1HAwCAAAAC0lEQVR42mNkYAAAAAYAAjCB0C8AAAAASUVORK5CYII={%endif%}" data-src="{{ slide.imageUrl | image_url: 'L' }}">
                {% endif %}
            </picture>
        {% endcapture %}
        
        
        <div class="item">
            {%if slide.itemUrl != "" %}
                <a href="{{slide.itemUrl}}" title="{{title}}">{{imgSource}}</a>
            {% else %}
                {{imgSource}}
            {% endif %}
        </div>
    {% endfor %}
</section>

<style>
    /*para que aparezca primera diapo al cargar*/
    .owl-carousel{
        display:block;
    }
    .owl-carousel .item:first-child img{
        display:block;
        width:100%;
        height:auto;
    }
    .owl-carousel .item:not(:first-child) img{
        display:none
    }
    .owl-carousel .item img[src*="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAQAAAC1HAwCAAAAC0lEQVR42mNkYAAAAAYAAjCB0C8AAAAASUVORK5CYII="]{
        width:auto;
    }
</style>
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

## Implementación 

```js
{{ "tag" | new_get_slider: "componente del slider" }}
```
#### Ejemplo
```js
{{ "slider_inicio" | new_get_slider: "Inicio > Slider Principal" }}
```



# Slider antiguo 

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
{% endfor %}
```

|variable | descripción |
| ------ | ----------- |
| `{{ slide.id }}`       |   id del slide                 |
| `{{ slide.item_url }}`        | url imagen desktop             |
| `{{ slide.url }}`             | url de destino del slide       |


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


