El pie de página o footer es un componente de apoyo que se ubica en la parte inferior de una página web para desplegar _**información secundaria**_ como: _información de contacto, terminos y condiciones, información de la empresa, etc..._ 

En la definición de `HTML 5` se agregó una etiqueta footer que le indica a los buscares que la información contenida dentro de footer es secundaria, es por ello que se recomienda usar dicha etiqueta para definir el **pie de página**  

```html
<footer>
   ... 
</footer>
```

Después de definir el componente puedes llamarlo así: 

```django
{{ "pie de página" | get_component}}
```