## Template 2019

## Template Anteriores
```html
<!-- Botón que llama al modal -->
<button type="button" class="btn btn-primary" data-toggle="modal" data-target="#idModal">
   Abrir Modal
</button>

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
   (function(){
      $('#my-modal').modal({
         show: 'false'
      });
   })()
</script>
```