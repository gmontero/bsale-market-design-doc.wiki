| código  |    descripción  |
| ---- | ----- |
|`{{pay_types}}`| `arreglo` trae todos los medios de pagos activos del sitio |
|`{{pay.image}}`| `url` imagen del medio de pago|
|`{{pay.name}}`| Nombre del medio de pago |


```html
{% for pay in pay_types %}
   {% if pay.image != null %}
       <img src="{{pay.image | image_url: 'S' }}" title="{{pay.name}}" alt="{{pay.name}}">
   {% else %}
      {{pay.name}}
   {%endif%}
{% endfor %}
```