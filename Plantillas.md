## Estructura Básica
La estructura básica de una plantilla debe utilizar los componentes [[head | componente head]], [[body| componente body]], [[Cabecera | componente cabecera]] y [[Pie de Página | Componente pie de página]].

```html
<!DOCTYPE html>
<html lang="es">
   <head>
      {{ 'head' | get_component }}
   </head>
   <body>
      {{ 'body' | get_component }}
      {{ 'Cabecera' | get_component }}
      ...
      {{ 'Pie de Página' | get_component }}
   </body>
</html>
```

## Tipos de Plantillas
* [[ Artículo | Plantilla Artículo]]
* [[ Blog | Plantilla Blog]]
* [[ Buscador | Plantilla Buscador ]]
* [[ Carro | Plantilla Carro]]
* [[ Colección | Plantilla Colección]]
* [[ Compra completada | Plantilla Compra Completada]]
* [[ Error Checkout | Plantilla Error Checkout]]
* [[ Formulario | Plantilla Formulario]]
* [[ Formulario Error | Plantilla Formulario Error ]]
* [[ Formulario Ok | Plantilla Formulario Ok ]]
* [[ Inicio (Página Principal)| Plantilla Inicio]]
* [[ Marca | Plantilla Marca]]
* [[Pagina no encontrada (error 404) | Plantilla Página No Encontrada (error 404)]]

