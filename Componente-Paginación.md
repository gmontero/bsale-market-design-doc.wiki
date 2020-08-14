<sub><sup>[[Home]] > [[Componente]] > Componente paginación </sup></sub>

Se puede utilizar en:
* Colecciones
* Búsquedas
* Colecciones por Marcas
* Blog
​
# Paginación
​
Dentro de cualquiera de estas páginas, existe un objecto **pagination** con la información de la paginación, el cual contiene las siguientes propiedades:
​
| Variable | Descripción |
| -------- | ----------- |
| `{{pagination.total}}`| número con el total de páginas |
| `{{pagination.current}}`| número de la página actual |
| `{{pagination.prev}}`| link con la página anterior (no va a existir al estar en la primera página) |
| `{{pagination.next}}`| link con la página siguiente (no va a existir al estar en la última página) |
| `{{pagination.pages}}`|  `object` si hay más de una página, contiene una lista con todas las páginas disponibles. | 
| `{{page.url}}`| link a la página |
| `{{page.number}}`|  número de la página | 
| `{{page.current}}`| `boolean` **true** si es la página actual, **false** si no lo es |

```django
{% for page in pagination.pages %}
   {{page.url}}
   {{page.number}}
   {{page.current}}
{% endfor %}

```

### Ejemplo de `{{pagination.pages}}`

1. El objecto `{{pagination.pages}}` siempre devolverá 5 o menos páginas, de esta forma si tengo 5, 10 , 20 etc... siempre retornará una estructura de 5 páginas. Si existen menos de 5 se devolverán esas páginas.
2. La pagina actual `{{page.current}}` siempre irá hacia el centro de la paginación, a menos que ocupe los lugares primero, segundo, penúltimo, o último. Por ejemplo: 

* Si tengo 10 páginas y estoy en la pagina 1
<table>
<tr><td><u>1</u></td><td>2</td><td>3</td><td>4</td><td>10</td></tr>
</table>

* Si tengo 10 páginas y estoy en la pagina 4
<table>
<tr><td>1</td><td>3</td><td><u>4</u></td><td>5</td><td>10</td></tr>
</table>

* Si tengo 10 páginas y estoy en la pagina 8
<table>
<tr><td>1</td><td>7</td><td><u>8</u></td><td>9</td><td>10</td></tr>
</table>

* Si tengo 10 páginas y estoy en la pagina 10
<table>
<tr><td>1</td><td>7</td><td>8</td><td>9</td><td><u>10</u></td></tr>
</table>





​
## Componente
​
El siguiente ejemplo contiene el [componente pagination de Bootstrap](https://getbootstrap.com/docs/4.5/components/pagination). También se puede crear una estructura personalizada. Se recomienda crear un componente ```paginacion``` y llamarlo en ```Coleccion - Buscador - Marca``` y ```Blog```.
​
```html
{% if pagination.pages %}
<nav>
    <ul class="pagination justify-content-center">
        {% if pagination.prev %}
            <li class="page-item">
                <a class="page-link" href="{{ pagination.prev }}"><i class="fas fa-angle-left"></i></a>
            </li>
        {% endif %}
        {% for page in pagination.pages %}
            <li class="page-item{% if page.current %} active{% endif %}">
                {% if page %}
                    <a class="page-link" href="{{ page.url }}">{{ page.number }}</a>
                {% else %}
                    <span class="page-link cursor-default">..</span>
                {% endif %}
            </li>
        {% endfor %}
        {% if pagination.next %}
            <li class="page-item">
                <a class="page-link" href="{{ pagination.next }}"><i class="fas fa-angle-right"></i></a>
            </li>
        {% endif %}
    </ul>
</nav>
{% endif %}
```
​
## Personalizar estilos
​
Para sobreescribir los colores que Bootstrap agrega por defecto a la paginación, es necesario agregar el siguiente css en el archivo **modificaciones.css** con los colores de la tienda:
​
```css
/* color de números e íconos */
.page-link {
    color: grey;
}
​
/* color al clickear un botón */
.page-link:focus {
    box-shadow: 0 0 0 0.2rem rgba(255, 0, 0, .25);
}
​
/* color de la página actual */
.page-item.active .page-link {
    background-color: red;
    border-color: red;
}
```
​
# Paginación Antigua

```html
{{''| paginate:'String boton anterior ','String boton siguiente',''}}
```

### Componente

Para usar iconos se recomienda usar [Font Awesome](https://fontawesome.com/)

```html
<div class="bs-pagination">
{{ '' | paginate: '<i class="fas fa-angle-left"></i>', '<i class="fas fa-angle-right"></i>', '' }}
</div>
<script>
    (function paginate(){
        var active = document.querySelector(".bs-pagination .actual");
        var next = active ? active.parentElement.nextElementSibling : undefined;
        var prev = active ? active.parentElement.previousElementSibling : undefined;
        if(next){next.classList.add("page-next");}
        if(prev){prev.classList.add("page-prev");}
    })();
</script>
```
### CSS
En el archivo `modificaciones.css` agregar

```css
/********************
pagination
********************/
.bs-pagination ul{
    display:flex;
    flex-wrap:wrap;
}
.bs-pagination li a{ /*borra todos*/
    display:none;
}
/* solo muestra los que cumplen las condiciones */
.bs-pagination li:first-child a,
.bs-pagination li:last-child a,
.bs-pagination li:nth-child(2) a,
.bs-pagination li:nth-last-child(2) a,
.bs-pagination li.page-prev a,
.bs-pagination li.page-next a,
.bs-pagination span{
    display:flex;
    justify-content:center;
    align-items:center;
    width:2.5rem;
    height:2rem;
}
```

## Estructura:

### Si estás en la primera página (1)

```html
<ul>
   <li>
      <span class="actual">1</span>
   </li>
   <li>
      <a href="...">2</a>
   </li>
   <li>
      <a href="...">3</a>
   </li>
   <li>
      <a class="pagination next" href="...">Siguiente</a>
   </li>
</ul>
```

### Si estás en la siguiente página (2)

```html
<ul>
   <li>
      <a class="pagination previous" href="...">Anterior</a>
   </li>
   <li>
      <a href="...">1</a>
   </li>
   <li>
      <span class="actual">2</span>
   </li>
   <li>
      <a href="...">3</a>
   </li>
   <li>
      <a class="pagination next" href="...">Siguiente</a>
   </li>
</ul>
```

### Si estás en la ultima página (3)

```html
<ul>
   <li>
      <a class="pagination previous" href="...">Anterior</a>
   </li>
   <li>
      <a href="...">1</a>
   </li>
   <li>
      <a href="...">2</a>
   </li>
   <li>
      <span class="actual">3</span>
   </li>
</ul>
```

