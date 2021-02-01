### Tipos
* [[Componente "Modal > Inicio" | Componente Modal Inicio]]
  * [Modal Encargar](#Modal-encargar)
* [Template Anteriores](#Template-Anteriores)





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
