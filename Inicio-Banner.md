# Actualización componente Banner

El componente banner se reestructuró para permitir que su funcionalidad sea similiar al componente slider carrousel, esto quiere decir que se puede agregar una descripcion breve a cada una de las diapostivas.
Es importante mencionar que para visualizar el banner es necesario asignarle un **tag** dentro de la configuración, esto permite identificarlo cuando quiera ser utilizado.

## Nuevas funciones
1. Permite agregar una descripción breve a cada una de las diapositivas en el banner para mejorar el SEO.
2. Implementación de **tag** para dinamizar la administración de banners.

## Observación
Solo basta con asignar imagenes en version de escritorio para que se vean tambien visualizadas en dispositivos mobiles, ya que la configuración y diseño de los distintos banners se realizan de manera interna en el componente.

## Componente
```django
<section class="row">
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
        
        <a title="{{title}}" href="{{slide.itemUrl}}">
            <div class="bs-img-square cover">
                <picture>
                    <img title="{{title}}" 
                        alt="{{title}}" 
                        class="img-fluid lazy" 
                        src="{{ slide.imageUrl | image_url: 'T' }}" 
                        data-src="{{ slide.imageUrl | image_url: 'X' }}"
                        onerror="this.onerror=null;this.src='{{slide.imageUrl}}';">
                </picture>
            </div>
        </a>
   {% endfor %}
</section>
```

## Implementación 
1. Crear y configurar el banner previamente.
2. Realizar la llamada del componente de la siguiente manera:

```js
{{ "tag asignado" | new_get_slider: "nombre del componente" }}
```
## Ejemplo
```js
{{ "slider_inicio_1" | new_get_slider: "Inicio > Banner" }}
```

