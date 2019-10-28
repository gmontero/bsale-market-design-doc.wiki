### Tipos
* [Template 2019 versión 4.0.0](#Template-2019)
  * [Modal Encargar](#Modal-encargar)
* [Template Anteriores](#Template-Anteriores)

# Template 2019

En los nuevos [[Template versión 4]] utilizan `bootstrap 4.3`.

Es necesario [[crear un componente|Modal-Popup#componente-modal--inicio]] `Modal > Inicio` , y crear una [[plantilla modal-inicio | Modal-Popup#plantilla-modal-inicio]].

#### Novedades

1. El modal no se dibuja si no tiene contenido, esto es si la etiqueta<br>`<div class="modal-body"></div>` está vacía.
> #### Sin Contenido, No se dibuja
>
> ```html
> <div class="modal-body">
>   <!-- contenido:inicio --> 
>                   
>   <!-- contenido:fin -->
> </div>
> ```
> #### Con Contenido, Se dibuja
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
> | `delay` | `number` permite definir cuánto ***segundos*** esperar antes de que se cierre el modal por si sólo.| 
> | `showAlways` | `true` el modal aparece cada vez que el cliente visita la página inicio <br><br> `false` sólo se cargará la primera vez que el cliente visite el sitio, no volverá a aparece hasta que:<br> 1. ***El cliente borre las cookies del navegador*** <br> 2. ***El [contenido](#sin-contenido-no-se-dibuja) del modal cambie*** |
> | `showOnceADay` | `true` Muestra el modal una vez al dia <br>`false` |


> #### Definir configuración
> ```js
> {% capture config_modal %}
>
>   "delay":15,
>   "showAlways":false
>
> {%endcapture%}
> ```
> Configuración del Modal 
> * Desaparece después de 15 segundos
> * Sólo se carga la primera vez que el cliente visita el sitio 
> ```js
> {% capture config_modal %}
>
>   "delay":20,
>   "showAlways":true
>
> {%endcapture%}
> ```
> Configuración del Modal 
> * Desaparece después de 20 segundos
> * Se carga siempre que el cliente visita al sitio. 
> ```js
> {% capture config_modal %}
>
>   "delay":30,
>   "showOnceADay":true
>
> {%endcapture%}
> ``` 
> Configuración del Modal 
> * Desaparece después de 30 segundos
> * Se carga una vez al día. 

3. Se puede configurar el tamaño editando la variable `{{modal_size}}`
> ```
>    {% assign modal_size = 'md' %}
> ```

> | formato | tamaño |
> | ------- | ------ |
> | `"lg"` | Grande |
> | `"md"` | Normal, por defecto |
> | `"sm"` | Pequeño |

### Componente Modal > Inicio

Es importante que el componente `Modal > Inicio` sea igual a esta configuración 

```django
<!-- 
    documentacion: https://github.com/gmontero/bsale-market-design-doc/wiki/Modal-Popup
-->

{% assign modal_size = 'md' %}
{% capture config_modal %}

   "delay":20,
   "showAlways":true

{% endcapture %}

<div id="modal-inicio" class="modal fade show" 
     data-bs="modal" data-info='{ {{config_modal}} }' 
     tabindex="-1" role="dialog">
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

## Modal Encargar 

Para poder encargar productos es necesario crea un formulario de nombre **encargar**, con los siguientes campos. 

| nombre del campo | tipo de dato | Validación |
| ---------------- | ------------ | ----------- |
| _nombre_producto_  | Campo de texto | Texto |
| _sku_producto_     | Campo de texto | Texto |
| _enlace_producto_  | Campo de texto | Texto |
| _nombre_           | Campo de texto | Texto |
| _e-mail_           | Campo de texto | Email |
| _mensaje_          |  Área de texto | Texto |

> Es posible agregar otros campos pero estos son obligatorios
>
> `nombre_producto`, `sku_producto`, `enlace_producto` son campos que el cliente no verá cuando se despliega el formulario, estos se llenan automáticamente con javascript.  

# Template Anteriores

Los template hasta 2018 usaban [Bootstrap 3](https://getbootstrap.com/docs/3.4/javascript/#modals-options), su modal se construye así:

```django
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
      $('#idModal').modal('show');
   })()
</script>
```

El componente debe ser llamado en la pantalla donde se va a desplegar 
