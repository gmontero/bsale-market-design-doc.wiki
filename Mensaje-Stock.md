Desde los [[template version 4.0.0 | Template-versión-4 ]] se puede configurar el mensaje que mostrará el producto según el stock que presente su variante, para esto es necesario crear un componente: `Product > detalle > stock`

### Componente `Product > detalle > stock`

#### 1. Estructura Básica

Dentro de la etiqueta `capture` deben ir las configuraciones del mensaje donde:

| atributo | significado |
| ----- | ----------- |
| `0` | mensaje cuando el producto no tiene stock | 
| `full` | mensaje cuando hay stock | 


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

#### 2. Componente Básico

```django
{% if product.classification != 1 %}
    {% capture stock %}

        "0": "Agotado", 
    	"full": "muchos"
	
    {% endcapture %}
    <div data-bs="product.stock" data-bs data-info='{ {{stock}} }'>
    </div>
{% endif %}
```


#### 3. Break point 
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
De esta forma
* Si no quedan productos (`0`) mostrará **Agotado**
* Si quedan 5 o menos productos mostrara **Últimas unidades**
* Si quedan 10 o menos productos mostrará **Quedan pocas unidades**
* Si hay más de 10 unidades mostrará **Con Stock**

