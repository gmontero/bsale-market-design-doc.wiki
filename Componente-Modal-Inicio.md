## Componente `Modal > Inicio`
```django
{% assign modal_size = 'md' %}
{% titulo = "" %} <!--texto de titulo del modal --> 
{% capture config_modal %}

   "delay":4,
   "show":"always"
  
{% endcapture %}

<div id="modal-inicio" class="modal fade show" data-bs="modal" data-info='{ {{config_modal}} }' tabindex="-1" role="dialog">
    <div class="modal-dialog modal-{{modal_size}}" role="document">
        <div class="modal-content">
            {% if titulo.size > 0 %}
             <div class="modal-header">
               <h5 class="modal-title">{{titulo}}</h5>
                 <button type="button" class="close" data-dismiss="modal" aria-label="Close"><span aria-hidden="true">&times;</span></button>
              </div>
            {% else %}
            <div><button type="button" class="close" data-dismiss="modal" aria-label="Close"><span aria-hidden="true">&times;</span></button></div>
           {% endif %}
            <div class="modal-body">
                <!-- contenido acá -->



                <!-- contenido acá -->   
            </div>
        </div>
    </div>
</div>
```
## Configuración 

|configuración	|significado|
|---|---|
|delay	|number permite definir cuánto segundos esperar antes de que se cierre el modal por si sólo.|
|show	|"once" (una vez) carga el modal sólo la primera vez que se pueda.<br>"day" (día) se carga una vez al día.<br>"always" (siempre) carga el modal siempre que se cargue la página.|

Las condiciones se cumplen hasta que
1. El cliente borre las cookies del navegador
2. El contenido del modal cambie

## Implementación

1. Crear un componente de nombre `Modal > Inicio`
2. Insertar el componente dentro del componente inicio 
> ```django
> {{ "Modal > Inicio" | get_component }}
>```