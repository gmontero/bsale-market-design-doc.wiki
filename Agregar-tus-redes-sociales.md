## Font awesome 4 

```html
{% for rrss in site.social_networks %}
   {% assign social_network = element[1] %}
   {% assign rs_title = rrss.title | downcase %}
   {% if rs_title == 'whatsapp' %}
      <a class="btn" 
         href="https://web.whatsapp.com/send?phone={{ rrss.value | replace: "+", ""}}"
         target="_blank" title="enviar whatsapp" rel="me nofollow">
            <i class="fa fa-{{ rs_title }} fa-2x" aria-hidden="true"></i>
      </a>
   {%else%}
      <a class="btn" href="{{ rrss.value }}"  target="_blank" title="visitanos en {{rrss.title}}" rel="me nofollow">
         <i class="fa fa-{{ rs_title }} fa-2x" aria-hidden="true"></i>
      </a>
   {%endif%}
{% endfor %}
```
## Font awesome 5 (template nuevos)

```html
{% for rrss in site.social_networks %}
   {% assign social_network = element[1] %}
   {% assign rs_title = rrss.title | downcase %}
   {% if rs_title == 'whatsapp' %}
      <a class="btn d-none d-sm-inline-block" 
         href="https://web.whatsapp.com/send?phone={{ rrss.value | replace: "+", ""}}"
         target="_blank" title="enviar whatsapp" rel="me nofollow">
            <i class="fab fa-{{ rs_title }} fa-2x" aria-hidden="true"></i>
      </a>
      <a class="btn d-inline-block d-sm-none" 
         href="https://api.whatsapp.com/send?phone={{ rrss.value | replace: "+", ""}}"
         target="_blank" title="enviar whatsapp" rel="me nofollow">
            <i class="fab fa-{{ rs_title }} fa-2x" aria-hidden="true"></i>
      </a>
   {%else%}
      <a class="btn" href="{{ rrss.value }}"  target="_blank" title="visitanos en {{rrss.title}}" rel="me nofollow">
         <i class="fab fa-{{ rs_title }} fa-2x" aria-hidden="true"></i>
      </a>
   {%endif%}
{% endfor %}
```

### Te podría interesar 

[[compartir en redes sociales]]