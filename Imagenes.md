
## ¿Cómo utilizar imágenes en Bsale?

Hay diferentes 2 formas de utilizar imágenes en Bsale:

### 1. Imágenes relacionadas a contenido
Son imágenes que cargas mediante configuraciones relacionadas a contenido de tu sitio como:
* [[productos]]
* [[artículos | Blog y Artículos]]
* [[colecciones | Colección, Marcas y Búsqueda]]
* [[medios de pago]]
* [[sliders | https://github.com/gmontero/bsale-market-design-doc/wiki/Slider-Carrusel]]

Estas utilizan variables que son cargadas desde donde se crea este contenido.

#### Por ejemplo: 
> Para llamar a una imagen de producto, debe cargar la imagen desde la "Descripción web", ir a un componente que se cargue en la plantilla del producto y y llamar a la imagen utilizando su [[variable | productos]].
> ```django
>  <img src="{{ product.defaultImage | image_url }}">
> ```

### 2. Imágenes Independientes

Cuando se habla de imágenes independiente se hace referencia a imágenes que no se cargan mediante otras configuraciones como "Descripcion web" o "sliders".
#### Por ejemplo: 
> "Si quiero poner en mi _pie de página (footer)_ la imagen del logo de Sercotec y un logotipo de compra segura" 

Para poder utilizar  imágenes debes seguir los siguientes pasos:
1. Subir tus imágenes dentro del menú
   > `Tienda en línea` > `Diseño` > `Archivos`
   >
   >![](https://raw.githubusercontent.com/gmontero/bsale-market-design-doc/master/images/cargar%20imagenes.png)
   >
   > hacer clic en el signo `+`
   > ![](https://raw.githubusercontent.com/gmontero/bsale-market-design-doc/master/images/subir-imagen.png)


2. Llamar a esta imagen dentro de un [[componente | Cómo-usar-Componentes]] o plantilla mediante el filtro liquid `image_url`
   > ```django
   > <img src="{{ "nombre-de-tu-image.png" | image_url }}">
   > ```


## ¿De que tamaño deben ser las imágenes? 

En los templates de  Bsale no hay tamaños predefinidos,  sin embargo te recomendamos los siguiente tamaño para que aproches mejor los formatos de pantalla. 

| imagen | ancho | alto| ratio | formato |
|---|---:|---:|:---:|---|
| Productos | 1080px | 1080px | 1:1| Cuadrado | 
| Slider Principal escritorio | 1920px | 1080px | 16:9 | Apaisado | 
| Slider Principal Celular | 1080px | 1080px | 1:1 | Cuadrado | 
| Colección | 1920px | 640px | 21:9 | Apaisado |

| Filtro | ancho máximo | alto máximo | 
|:---:|:---:|:---:|
| T | 100 | 100 |
| S | 240 | 240 | 
| M | 400 | 400 | 
| L | 800 | 800 | 
| X | 1200 | 1200 | 
| O | original | original | 

 


 


   


- [[filtros de imagen |get-file,--llamar-archivos-e-imagenes-a-tu-plantilla#imágenes]]
- cómo obtener [[imagenes cuadradas | imagenes-siempre-cuadradas]]