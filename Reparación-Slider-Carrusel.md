Si el ocurren problemas en la imprementación del slider/carrusel puedes crear un componente con el siguente código y llamarlo como:
```
{{'nombre slider' | get_slider: "nombre del componente"}}
```
### Componente

```html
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
        $("#slider-{{ slider.id }}").owlCarousel(
            {
                items: config.items,
                autoPlay: 5000,
                stopOnHover: true,
                video:true,
                nav: config.nav,
                onInitialized: x,
                onResized: x,
                onTranslate: stopVideo 
            }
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