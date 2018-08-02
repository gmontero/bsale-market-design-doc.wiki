<sub><sup>[[Home]] > [[Plantillas]] > Plantilla Formulario </sup></sub>

Es la plantilla donde se carga el [[componente formulario | Componente Formulario]]
## URL
`tusitio.com/form/nombre-formulario`

## Estructura Básica
```html
<!DOCTYPE html>
<html lang="es">
   <head>
      {{ 'head' | get_component }}
   </head>
   <body>
      {{ 'body' | get_component }}
      {{ 'Cabecera' | get_component }}
      {{ 'Formulario' | get_component }}
      {{ 'Pie de Página' | get_component }}
   </body>
</html>
```

## Ver también 
* [[Plantilla Formulario Error]]
* [[Plantilla Formulario Ok]]