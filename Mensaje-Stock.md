Desde los [[template version 4.0.0 | Template-versión-4 ]] se puede configurar el mensaje que mostrará el producto según el stock que presente su variante, para esto es necesario crear un componente: `Product > detalle > stock`

## Componente `Product > detalle > stock`

1. [Estructura Básica](#1-estructura-básica)
2. [Componente Básico](#2-componente-básico)
3. [Break point](#3-break-point)
4. [Mostrar cantidad de productos en stock](#4-mostrar-cantidad-de-productos-en-stock)
5. [Agregar elementos html](#5-agregar-elementos-html)
6. [Condicionar la configuración según atributos del producto](#6-condicionar-la-configuración)

### 1. Estructura Básica


Dentro de la etiqueta `capture` deben ir las configuraciones del mensaje donde:

| atributo | significado |
| ----- | ----------- |
| `0` | mensaje cuando el producto no tiene stock | 
| `full` | mensaje cuando hay stock y/o el producto no controla stock | 


Cada atributo de la configuración debe comó estructura `JSON`:
* Los `atributos` y sus `valores` deben ir entre comillas dobles `"`
* Cada atributo debe ir separado de su valor por dos puntos `:`
> ```js
> "atributo":"valor"
>```
* Los atributos deben ir separados por comas `,`. El último atributo no puede tener una coma `,`
> ```js
> "atributo":"valor",
> "atributo2":"valor"
>```

### 2. Componente Básico

Es necesario crear un componente: `Product > detalle > stock` y llamarlo dentro del componente `Producto > detalle`.
```django
{% if product.classification != 1 %}
    {% capture stock %}

        "0": "Agotado", 
    	"full": "Con Stock"
	
    {% endcapture %}
    <div data-bs="product.stock" data-bs data-info='{ {{stock}} }'>
    </div>
{% endif %}
```

#### Llamado de Componente
```js
   {{"Product > detalle > stock" | get_component }}
```


### 3. Break point 
Puedes definir mensajes según la cantidad de productos que existan como en el siguiente ejemplo:

```django
{% if product.classification != 1 %}
   {% capture stock %}

       "0": "Agotado",
       "5": "Últimas unidades",
       "10": "Quedan pocas unidades",
       "full": "Con Stock"

   {% endcapture %}
   <div data-bs="product.stock" data-bs data-info='{ {{stock}} }'></div>
{% endif %}
```
De esta forma:
* Si no quedan productos (`0`) mostrará **Agotado**
* Si quedan ***5 o menos productos*** mostrará **Últimas unidades**
* Si quedan ***10 o menos productos*** mostrará **Quedan pocas unidades**
* Si hay ***más de 10 unidades*** mostrará **Con Stock**

### 4. Mostrar cantidad de productos en stock


> #### forma antigua
> También puedes personalizar el mensaje para mostrar el número exacto de productos que quedan utilizando el atributo `showUnits` dentro de esta debes definir 3 atributos
>
> | atributo | significado |
> | ----- | ----------- |
> | `before` | Mensaje que aparecerá antes de la cantidad de productos | 
> | `after` | Mensaje que aparecerá despues de la cantidad de productos | 
> |`unlimitedStock`| Mensaje que aparece cuando el producto no controla stock o permita venta con stock negativo |
> ```
> {% if product.classification != 1 %}
>    {% capture stock %}
>
>        "0": "Agotado", 
>    	"showUnits":{
>    	    "before": "Quedan",
>    	    "after": "productos",
>    	    "unlimitedStock": "Producto en Stock"
>    	}
>	
>    {% endcapture %}
>    <div data-bs="product.stock" data-bs data-info='{ {{stock}} }'></div>
>
> {% endif %}
> ```
> ##### Ejemplo producto con 7 de stock
> ```
> "showUnits":{
>    	    "before": "Sólo quedan",
>    	    "after": "productos",
>    	    "unlimitedStock": "Producto en Stock"
>    	}
> ```
>
> Mensaje 
> ```
> Sólo quedan 7 productos
> ```
>
> ##### Ejemplo producto que no controla stock
> ```
> "showUnits":{
>    	    "before": "Sólo quedan",
>    	    "after": "productos",
>    	    "unlimitedStock": "Producto en Stock"
>    	}
> ```
>
> Mensaje 
> ```
> Producto en Stock
> ```


#### Forma nueva
Para poder mostrar la cantidad de productos que queda en stock se utiliza la variable `{cantidad}` que es reemplazada por el stock del producto
```json
     "0": "agotado",
     "1": "queda {cantidad} producto",
     "5": "quedan {cantidad} productos",
  "full": "en stock"
``` 
de esta forma:
* si no quedan productos se mostrará el mensaje **agotado**
* si queda un sólo producto **queda 1 producto**
* si quedan 5 o menos productos, por ejemplo 4 se mostrará **quedan 4 productos**
* si quedan más de 5 producto, por ejemplo 6 se mostrará el mensaje `"full"` **en stock**




### 5. Agregar elementos html

Puedes agregar elementos html a los mensaje, pero dejes emplear comillas escapadas si empleas etiquetas `style`, `id` o `class`

#### Texto en negrita

```django
{% if product.classification != 1 %}
    {% capture stock %}

        "0": "<b>Agotado</b>", 
    	"full": "muchos"
	
    {% endcapture %}
    <div data-bs="product.stock" data-bs data-info='{ {{stock}} }'>
    </div>
{% endif %}
```

#### Texto con etiqueta y comillas escapadas
```django
{% if product.classification != 1 %}
    {% capture stock %}

        "0": "<span style=\" color: red; \">Agotado</span>", 
    	"full": "muchos"
	
    {% endcapture %}
    <div data-bs="product.stock" data-bs data-info='{ {{stock}} }'>
    </div>
{% endif %}
```

### 6. Condicionar la configuración

También puedes condicionar el tipo de mensaje utilizando una validación `if`
 
```django
{% if product.classification != 1 %}
    {% capture stock %}

        "0": "Agotado", 
        {% if product.brand contains "huawei" %}
    	   "5": "Últimas unidades", 
    	   "full": "Producto en Stock"
        {% elsif product.brand contains "lg" %}
    	   "showUnits":{
    	       "before": "Quedan",
    	       "after": "Celulares",
    	       "unlimitedStock": "En Stock"
    	   }
    	{% else %}
    	   "showUnits":{
    	       "before": "Quedan",
    	       "after": "Productos",
    	       "unlimitedStock": "Producto en Stock"
    	   }
    	{% endif %}
	
    {% endcapture %}
    <div data-bs="product.stock" data-bs data-info='{ {{stock}} }'></div>
{% endif %}
```

En el ejemplo:
Si los productos no tienen stock mostrará **"Agotado"**
* Si la marca del producto es Huawei:
  * Si quedan 5 o menos el mensaje será **"Últimas unidades"**.
  * Si quedan más de 5 Unidades **"Producto en Stock"**. 

* Si la marca del producto es LG:
  * Si el stock es mayor a 0 mostrará **"Quedan** `n*` **Celulares"**
  * Si el producto no controla stock mostrará **"En Stock"** 

* Si el producto no es ni el Huawei ni LG:
  * Si el stock es mayor a 0 mostrará **"Quedan** `n*` **Productos"**
  * Si el producto no controla stock mostrará **"Producto en Stock"** 

> (*)n cantidad de productos
