## Template 2019

En los nuevos template `Versión 4.0.0` utilizan `bootstrap 4.3`.

Es necesario [[crear un componente|Modal-Popup#componente-modal--inicio]] `Modal > Inicio` , y crear una [[plantilla modal-inicio | Modal-Popup#plantilla-modal-inicio]].

#### Novedades

1. El modal no se dibuja si la etiqueta `<div class="modal-body"></div>` está vacía.
> #### No se dibuja
> ```html
> <div class="modal-body">
>   <!-- contenido:inicio --> 
>                   
>   <!-- contenido:fin -->
> </div>
> ```
> #### Se dibuja
> ```html
> <div class="modal-body">
>   <!-- contenido:inicio --> 
>      necesitas escribir el contenido              
>   <!-- contenido:fin -->
> </div>
> ```

2. Cuenta con configuración

> | configuración | significado |
> | ---- | ---- |
> | `delay` | permite definir cuánto ***segundos*** esperar antes de que se cierre el modal por si sólo.| 


### Componente Modal > Inicio
```html
<!-- 
define si el modal aparecerá siempre que el cliente recargue su pagina
    
    aparece_siempre = TRUE  : se muestra siempre.
    aparece_siempre = FALSE : sólo se muestra la primera vez que el cliente entra.
    
    tamaños de modal
    'lg' = grande
    'md' = normal
    'sm' = pequeño
    
    

    "delay" corresponde a la cantidad de tiempo en segundos que demorara el modal en cerrarse. 
-->

{% assign aparecer_siempre = true %}
{% assign modal_size = 'md' %}

{% capture config_modal %}

"delay": 20

{%endcapture%}

<div id="modal-inicio" class="modal fade show" data-bs="modal-{{aparecer_siempre | downcase}}" data-info='{ {{config_modal}} }' tabindex="-1" role="dialog">
    <div class="modal-dialog modal-{{modal_size}}" role="document">
        <div class="modal-content">
            <div>
                <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                    <span aria-hidden="true">&times;</span>
                </button>
            </div>
            <div class="modal-body">
                <!-- contenido:inicio --> 
                   
                <!-- contenido:fin -->
            </div>
        </div>
    </div>
</div>
```
### Plantilla modal-inicio
1. Entrar a `Diseño` > `Plantillas`.
1. Crear una plantilla de nombre:  ***modal-inicio***.
2. Marcar la opción ***Definir como hoja***. 
3. Insertar componente `Modal > Inicio` con `get_component`.
> ```js
> {{'Modal > Inicio' | get_component }}
> ```


## Template Anteriores

Los template hasta 2018 usaban `bootstrap 3`, su modal se construye así:

```html

<!-- Modal -->
<div id="idModal" class="modal fade" role="dialog">
  <div class="modal-dialog">

    <!-- contenido -->
    <div class="modal-content">
      <div class="modal-header">
        <button type="button" class="close" data-dismiss="modal">&times;</button>
        <h4 class="modal-title">
           Título del modal
        </h4>
      </div>
      <div class="modal-body">
        <!-- aquí va el contenido -->


        <!-- aquí va el contenido -->
      </div>
      <div class="modal-footer">
        <button type="button" class="btn btn-default" data-dismiss="modal">
          Cerrar
        </button>
      </div>
    </div>

  </div>
</div>

<script>
   // modal se abre al cargar la página 
   (function(){
      $('#idModal').modal({
         show: 'true'
      });
   })()
</script>
```
Más documentación en [aquí](https://getbootstrap.com/docs/3.4/javascript/#modals-options)