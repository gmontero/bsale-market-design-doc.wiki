<sub><sup>[[Home]] > [[Componente]] > Componente paginación </sup></sub>

Se puede utilizar en las colecciones, búsquedas, marcas, blog

Para el **filtro utilizado** se utiliza:
```
{{''| paginate:'Anterior','Siguiente',''}}

```

 Devuelve la siguiente estructura:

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