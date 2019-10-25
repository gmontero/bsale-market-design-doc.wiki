## Cargar tipografía 

Para trabajar con tipografías diferentes puedes emplear:
* [google fonts](https://fonts.google.com/)
* [adobe edge fonts](https://edgewebfonts.adobe.com)
* [cargar de tipografías mediante @font-face](Fuentes%2C-Letras-y-Tipografías#cargar-de-tipografías-mediante-font-face)

Cargando en el componente `style css > fuentes y letras` la tipografía y pegando el link de la fuente en este componente:

### Google fonts
```html
<link href="https://fonts.googleapis.com/css?family=Roboto" rel="stylesheet">
```

### Adobe edge fonts
```html
<script src="//use.edgefonts.net/aclonica.js"></script>
```

> NO SE RECOMIENDA USAR MÁS DE 3 FUENTES POR SITIO WEB, ya que ello aumenta el tiempo de carga de tu sitio

## Utilizar la tipografía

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

## Cargar de tipografías mediante @font-face

Si necesitas cargar una tipografía que no esté presente en ninguna librería de las antes presentadas puedes cargar una fuente directamente en el menú archivos mediante `@font-face`