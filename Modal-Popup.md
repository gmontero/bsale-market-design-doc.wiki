## Template 2019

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