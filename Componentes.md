## Funcionamiento Básico

**Definición del Componente**
```html
<div class="row">
   <div class="col">
      este es un componente de prueba
   </div>
</div>
```

**Utilización del Componente**
```html
<div class="container">
   {{ 'componente' | get_component }}
</div>
```

**Resultado**
```html
<div class="container">
   <div class="row">
      <div class="col">
         este es un componente de prueba
      </div>
   </div>
</div>
```