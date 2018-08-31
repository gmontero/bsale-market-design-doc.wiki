En Bsale existe 2 formas de ímplementar los  Slider o Carruseles 

## Forma Automática 

```js
{{ 'Nombre del Carrusel' | get_slider }}
```
Crea un carousel utilizando [owl.carousel](http://owlcarousel2.github.io/OwlCarousel2/) 

## Forma Manual 

```js
{{ 'Nombre del Carrusel' | get_slider: 'nombre del componente' }}
```

| variables | descripción |
| --------- | ----------- |
| `{{ id }}`  |           |
| `{{ name }}`  |         |
| `{{ description }}`  |  |
| `{{ active }}`  |       |
| `{{ options }}`  |      |
| `{{ height }}`  |       |
| `{{ videoWidth }}` |    |
| `{{ videoHeight }}` |   |
| `{{ slides }}` | `objeto`       |

```
{% for slide in slides %}
   {{ slide.id }}
   {{ slide.item_url }}
   {{ slide.url }}
   {{ slide.is_video }}
{% endfor %}
```

| variables | descripción |
| --------- | ----------- |
| `{{ slide.id }}`  |    id del slide       |
| `{{ slide.item_url }}`  |  url del contenido del slide  |
| `{{ slide.url }}`  |     url de destino del slide      |
| `{{ slide.is_video }}`  | `boolean`  Para saber si `{{ slide.item_url }}` es un video     |

### Ejemplo

```html
<div id="slider-{{ slider.id }}" 
     class="owl-carousel owl-theme c-standard-slider"
     data-name="{{ slider.name }}" 
     data-description="{{ slider.description }}">
     {% for slide in slider.slides %}
         {% if slide.is_video %}
             <div class="c-standard-slider__item--video" {% if slider.videoHeight != '' %}
                  style="height: {{slider.videoHeight}}px"{% endif %}>
                 <a class="owl-video" href="{{ slide.item_url }}"></a>
             </div>
         {% else %}
             <div class="c-standard-slider__item--image">
                 {% if slide.url != '' %}
                     <a href="{{slide.url}}">
                         <img src="{{ slide.item_url }}"{% if slider.height %} 
                              height="{{ slider.height }}"{% endif %} /> 
                     </a>
                 {% else %}
                     <img src="{{ slide.item_url }}"{% if slider.height != 'false' %} 
                          height="{{ slider.height }}"{% endif %} />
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
