## Componente 
```django
{% assign modal_size = 'md' %}
{% titulo = "" %} <!--texto de titulo del modal --> 
{% capture config_modal %}

   "delay":4,
   "show":"always"
  
{% endcapture %}


{% assign modal_size = 'md' %}
{% assign titulo = "hola" %} <!--texto de titulo del modal --> 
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