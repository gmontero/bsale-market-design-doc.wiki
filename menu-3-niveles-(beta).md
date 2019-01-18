```html
<ul class="bs-nav-menu navbar-nav position-relative">
    {% for item in menu %}
        {% assign sub_menu = item.ml_id | get_sub %}
        {% if sub_menu.size > 0  %}
            {% assign sub_sub_menu ="" %}
            {% for sub_item in sub_menu %}{% assign sub_sub_menu = sub_item.ml_id | get_sub %}{% if sub_sub_menu.size > 0 %}{%break%}{%endif%}{%endfor%}
             {%comment%}<!------ x > 8 && submenu 3 nivel  ----------------------------------------------------------------->{%endcomment%}
            {% if sub_menu.size > 8 or sub_sub_menu.size > 0 %}
                <li class="nav-item dropdown position-static">
                    <a class="nav-link dropdown-toggle" href="#" 
                                    id="navbarDropdown{{ forloop.index }}" 
                                    role="button" data-toggle="dropdown" 
                                    aria-haspopup="true" aria-expanded="false" 
                                    title="{{ item.ml_name }}">
                          {{ item.ml_name }}          
                    </a>
                    <div class="dropdown-menu" aria-labelledby="navbarDropdown{{ forloop.index }}">
                        <div class="row">
                        {% for sub_item in sub_menu %} 
                            {% assign sub_sub_menu = sub_item.ml_id | get_sub %}
                            {% if sub_sub_menu.size > 0 %}
                                <div class="col-lg-3">
                                    <a  class="mx-3 d-block"   
                                        href="#" 
                                        title="{{ sub_item.ml_name }}">
                                        {{ sub_item.ml_name }}          
                                    </a>
                                    <ul>
                                        {% for sub_sub_item in sub_sub_menu %}
                                            <li>
                                                <a  class="mx-3 d-block"   
                                                    href="#" 
                                                    title="{{ sub_sub_item.ml_name }}" style="background:silver">
                                                    {{ sub_sub_item.ml_name }}          
                                                </a>
                                            </li>
                                        {%endfor%}
                                    </ul>
                                </div>
                            {% else %}
                                <div class="col-lg-3">
                                    <a  class="mx-3 d-block"   
                                        href="#" 
                                        title="{{ sub_item.ml_name }}">
                                        {{ sub_item.ml_name }}          
                                    </a>
                                </div>
                            {% endif %}
                        {% endfor %}
                        </div>
                    </div>
                </li>
            {% else %}
            {%comment%}<!---- x <= 8 items en segundo nivel sin 3 ------------------------->{%endcomment%}
                <li class="nav-item dropdown">
                <a  class="nav-link dropdown-toggle" href="#" 
                    id="navbarDropdown{{ forloop.index }}" 
                    role="button" data-toggle="dropdown" 
                    aria-haspopup="true" aria-expanded="false" 
                    title="{{ item.ml_name }}">
                      {{ item.ml_name }}          
                </a>
                <div class="dropdown-menu" aria-labelledby="navbarDropdown{{ forloop.index }}">
                    {% for sub_item in sub_menu %}
                        <a class="dropdown-item" title="{{sub_item.ml_name}}" href="{{sub_item.ml_link}}">
                            {{sub_item.ml_name}}
                        </a>
                    {% endfor %}
                </div>
            </li>
            {% endif %}
        {% else %}
        {%comment%}<!------ sin sub menu ----------------------------------------------------------------->{%endcomment%}
            <li class="nav-item dropdown " style="position:static">
                <a  class="nav-link" 
                    href="#" 
                    title="{{ item.ml_name }}">
                      {{ item.ml_name }}          
                </a>
            </li>
        {% endif %}
    {% endfor %}
</ul>
```