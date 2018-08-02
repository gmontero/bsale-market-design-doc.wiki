<sub><sup>[[Home]] > [[Componentes]] > Formulario </sup></sub>

## Inserción de formularios

```

{{ "nombre formulario" | print_form: "Mensaje", "Botón", "req", "placeholder" }}

```
* **Nombre del formulario**: nombre que tiene el formulario en el sistema.
* **Mensaje**: Mensaje que de desplegará cuando se envíe el formulario.
* **Botón**: Contenido del botón, puede ser text o html
* **req** : texto que se concatenará después del placeholder
* **placeholder**: boolean 
  * **true**: el formulario se dibuja sin label pero con placeholder
  * **false**: el formulario se dibuja con label y placeholder

## Ejemplos
1. Formulario **con label**
```

{{ "contactanos" | print_form: "Gracias por contactarnos", "Enviar", "", "false" }}

```
2. Formulario **sin label**
```

{{ "contactanos" | print_form: "Gracias por contactarnos", "Enviar", "", "true" }}

```
3. Formulario **Botón con icono**

Icono en base a [[fontawesome.com | https://fontawesome.com/v4.7.0/icon/envelope/]]
```

{{ "contactanos" | print_form: "Gracias por contactarnos", "<i class="fa fa-envelope" aria-hidden="true"></i>", "", "true" }}

```

