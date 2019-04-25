<sub><sup>[[Home]] > [[Componente]] > Formulario </sup></sub>

Lista de variables que tiene un formulario

## Plantillas de Formularios

| Tipo de  plantilla | url |
| ------------------ | ---- |
| `Formulario` | **/form/**`{{nombre formulario}}` |
| `Formulario-exito`, `Formulario-error` | **/form/save/**`{{nombre formulario}}` | 

### Estructura básica Plantilla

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

## Variables 

| Código | Descripción |
| ------ | ----------- |
| `{{title}}` | nombre del formulario , sólo funciona en plantilla formulario |
| `{{msg}}` | Mensaje del formulario, puede ser de éxito o error |
| `{{error}}` | `true` error, `false` exito |

## Imprimir Formulario

```
{{ "nombre formulario" | print_form: "Mensaje", "Botón", "Requerido", Placeholder }}
```
| Variables | Descripción |
| --------- | ----------- |
| Mensaje | `String` Mensaje de éxito del formulario, debe ir entre comillas | 
| Botón | `String` Texto del botón , debe ir entre comillas |
| Requerido | `String` Texto que aparecerá si el campo es requerido, debe ir entre comillas |
| Placeholder | `Boolean` |
| Placeholder `true` |  el formulario se dibuja sin label pero con placeholder |
| Placeholder `false` | el formulario se dibuja con label y placeholder | 


### Ejemplos
#### 1. Formulario **con label**
```js

{{ "contactanos" | print_form: "Gracias por contactarnos", "Enviar", "", false }}

```
#### 2. Formulario **sin label**
```js

{{ "contactanos" | print_form: "Gracias por contactarnos", "Enviar", "", true }}

```
#### 3. Formulario **Botón con icono**

Icono en base a [[fontawesome.com | https://fontawesome.com/v4.7.0/icon/envelope/]]
```js

{{ "contactanos" | print_form: "Gracias por contactarnos", "<i class="fa fa-envelope" aria-hidden="true"></i>", "", true }}

```

