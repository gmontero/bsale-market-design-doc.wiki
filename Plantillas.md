## Tipos de Plantillas
| tipo | 
| ---- | 
| Artículos|
| Blog |
| Buscador |
| Carro |
| Checkout Éxito |
| Colección |
| ~Creación de Cuenta~ `no editable*` |
| ~Cuenta de Usuario~ `no editable*`|
| Error checkout |
| Formulario |
| Formulario error |
| Formulario ok |
| Inicio|
| ~Login~ `no editable*` |
| Marca |
| Página no encontrada |
| Productos |
| ~Recuperar Contraseña~ `no editable*` |
> *Plantilla por defecto Bsale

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
Cada plantilla tiene una estructura única de [url](Url-ecommerce-Bsale) que permite identificar el tipo de contenido 
> [URL plantillas](Url-ecommerce-Bsale)
