## Cargar tipografía 

Para trabajar con tipografias diferentes puedes emplear [google fonts](https://fonts.google.com/) cargando en el componente `style css > fuentes y letras` la tipografía y pegando el link de la fuente en este componente:

```html
<link href="https://fonts.googleapis.com/css?family=Roboto" rel="stylesheet">
```
> NO SE RECOMIENDA USAR MÁS DE 3 FUENTES POR SITIO WEB, ya que ello aumenta el tiempo de carga de tu sitio

### Utilizar la tipografía

Dentro de el archivo `modificaciones.css` asigna la fuente al body

```css
body{
   font-family: 'Roboto', sans-serif;
}
```

Si quieres que sólo los títulos (`h1`,`h2`,`h3`, etc...) usen una fuente en particular 
```css
 h1,  h2,  h3,  h4,  h5,  h6,
.h1, .h2, .h3, .h4, .h5, .h6{
   font-family: 'Roboto', sans-serif;
}
```

