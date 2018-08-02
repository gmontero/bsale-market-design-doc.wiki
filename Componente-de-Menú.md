Este componente depende de los Menús de navegación que son configurados en `Tienda en Linea > Navegación` para más información [clic aquí](https://bsalehelp.zendesk.com/hc/es/articles/360004530854-CONFIGURACI%C3%93N-NAVEGACI%C3%93N)

## Definir Componente Menú
Debe crear un componente nuevo con `filtro a usar: get_component` dentro de este componente debe utilizar la siguiente estructura

#### Estructura Básica
```js
{% for link in menu %}
   {{link.ml_name}}
   {{link.ml_link}}
{% endfor %}
```
#### Estructura en html
```html
<ul>
   {% for link in menu %}
      <li><a href="{{link.ml_link}}">{{link.ml_name}}</a></li> 
   {% endfor %}
</ul>
```




```
{{ 'Nombre del Menú' | get_menu: 'Componente del menu' }}
```