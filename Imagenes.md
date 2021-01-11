
## ¿Cómo utilizar imágenes en Bsale?

Hay diferentes 2 formas de utilizar imágenes en Bsale:

### 1. Imágenes Independientes
Cuando se habla de imágenes independiente se hace referencia a imágenes que no se cargan mediante otras configuraciones como "Descripcion web" o "sliders".
Por ejempo si quiero poner en mi pie de pagina (footer) una imagen de un logo como Sercotec 

Para poder utilizar imágenes debes seguir los siguientes pasos:
1. Subir tus imágenes dentro del menú
   > `Tienda en línea` > `Diseño` > `Archivos`
   >
   >![](https://raw.githubusercontent.com/gmontero/bsale-market-design-doc/master/images/cargar%20imagenes.png)

2. Llamar a esta imagen dentro de un [[componente | Cómo-usar-Componentes]] o plantilla mediante el filtro liquid `image_url`
   > ```django
   > <img src="{{ "nombre-de-tu-image.png" | image_url }}">
   > ```


### 2. Imágenes relacionadas a contenido
Por una lado tienes imágenes relacionadas a contenido como imágenes de:
* [[productos]]
* [[artículos | Blog y Artículos]]
* [[colecciones | Colección, Marcas y Búsqueda]]
* [[medios de pago]]
* [[sliders | https://github.com/gmontero/bsale-market-design-doc/wiki/Slider-Carrusel]]

Estas utilizan variables con cargadas desde donde se crea este contenido. Por ejemplo para llamar a una imagen de producto, debe cargar la imagen desde la "Descripción web", ir a un componente que se cargue en la plantilla del producto y llamarlo siguiendo la estructura 
```django
 <img src="{{ product.defaultImage | image_url }}">
```

 


 


   


- [[filtros de imagen |get-file,--llamar-archivos-e-imagenes-a-tu-plantilla#imágenes]]
- cómo obtener [[imagenes cuadradas | imagenes-siempre-cuadradas]]