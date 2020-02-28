_**JSON Bsale**_ es una `variable global` que puede ser consultada desde cualquier página en los [[template 4.0.0 o superior | Template versión 4]] o superiores. En ella se guardan las configuraciones y datos de lo que está en pantalla con una estructura **JSON** que lo hace más fácil de gestionar al utilizar interacciones **Javascript**

**Para acceder a la variable sólo debes entrar a la `consola` del navegador y digitar:**
```console
 Bsale
```

### Objeto
```js 
  Bsale:{
     cart: Cart {items: 0, total: undefined, detail: Array(0), created: undefined}
     collections: […]
     config: {currency: {…}, country: "Chile", lang: "es-CL", addToCartLimit: 10, product: {…}, …}
     products: […]
  }
```

### Ejemplo de Consulta

Para acceder a los diferentes niveles de **JSON Bsale** sólo debes agregar un `.` y el nivel al que quieres ingresar, por ejemplo


#### Consultar Producto 
> Es necesario que esté parado en una página de producto para acceder a toda la información del producto, se hago esta misma consulta es una pagina que no tenga un producto la respuesta puede ser [vacía](#vacia)

```console
 Bsale.products
```

#### Consultar Variables de un producto 

```console
 Bsale.products[0].variants
```

#### Consultar Stock de una Variable de un Producto

```console
 Bsale.products[0].variants[0].stock
```
## Tipos de Respuestas
#### Vacía
* Si es un array 
```console
[]
```
* Variable inexistente 
```console
Uncaught TypeError:
```