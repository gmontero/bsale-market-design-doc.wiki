
## ¿Cómo utilizar imágenes en Bsale?

Para poder utilizar imágenes en Bsale debes seguir los siguientes pasos:
1. Subir tus imágenes dentro del menú
   > `Tienda en línea` > `Diseño` > `Archivos`
   >
   >![](https://raw.githubusercontent.com/gmontero/bsale-market-design-doc/master/images/cargar%20imagenes.png)

2. Llamar a esta imagen dentro de un [[componente | Cómo-usar-Componentes]] o plantilla mediante el filtro liquid `image_url`
   > ```django
   > <img src="{{ nombre-de-tu-image.png | image_url }}">
   > ```

- [[filtros de imagen |get-file,--llamar-archivos-e-imagenes-a-tu-plantilla#imágenes]]
- cómo obtener [[imagenes cuadradas | imagenes-siempre-cuadradas]]