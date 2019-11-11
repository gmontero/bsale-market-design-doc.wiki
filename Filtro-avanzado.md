```django
{% assign deleteAttibutes = "Atributo_borrado1,Atributo_borrado2" | split: ',' %}

<aside class="col-lg-3">
    <div class="bs-collection-filter">
        <form id="bs-collection-filter-form">
            <div class="row  mb-3">
                <h3 class="col-12 d-none d-lg-block">
                        Filtros
                </h3>
                <div class="col-12 d-flex d-lg-block align-items-center justify-content-between">
                    <a  class="btn btn-secondary order-lg-2"
                        href="{{ paginate.link }}">
                        <i class="fas fa-undo-alt"></i>
                        <span class="d-none d-sm-inline">Limpiar</span>
                    </a>
                    <a class="d-lg-none btn btn-link" 
                       href="#filter-toggle" 
                       data-toggle="collapse" role="button"
                       title="Filtros">
                        <h3 class="bs-filter-title">
                            Filtros
                            <i class="fas fa-caret-down"></i>
                        </h3>
                    </a>
                    <button class="btn btn-primary" type="submit">
                        <i class="d-none d-lg-inline fas fa-filter"></i>
                        Filtrar
                    </button>
                </div>
            </div>
            <div class="collapse d-lg-block" id="filter-toggle" >
                    {% if collection.limitPrice.minPrice != collection.limitPrice.maxPrice %}
                    <div>
                        <div class="panel-heading my-1">
                            <a class="btn btn-light d-flex justify-content-between align-items-center bs-filter-btn bs-rounded" 
                                data-toggle="collapse" 
                                href="#bs-collection-filter-price">
                                Precio
                                <i class="fas fa-angle-down"></i>
                            </a>
                        </div>
                        <div id="bs-collection-filter-price" class="panel-collapse collapse my-1">
                            <ul class="list-group">
                                <li class="list-group-item border-0">
                                    <div
                                        data-bs="filter.range"
                                        data-min="{{ collection.limitPrice.minPrice }}"
                                        data-max="{{ collection.limitPrice.maxPrice }}"
                                >
                                    </div>
                                </li>
                            </ul>
                        </div>
                    </div>
                    {% endif%}
           
                {% for attr in collection.attributes %}
                    {%assign flagAttr = false %}
                    {% for del in deleteAttibutes %}
                        {% if attr[0] == del %}
                            {%assign flagAttr = true %}
                            {{break}}
                        {% endif %}
                    {% endfor %}
                    <!-- elimina marca si esta en la url /brand/ -->
                    {% if attr[0] == "Brands" and current_url contains "/brand/" %}
                        {% assign flagAttr == true %}
                    {% endif %}
                    <!---------------------------->
                    {% if flagAttr == false %}
                        {% if attr[1].values.size > 0 %}
                            <div>
                                <div class="panel-heading my-1">
                                    <a
                                        class="btn btn-light d-flex justify-content-between align-items-center bs-filter-btn bs-rounded" 
                                        data-toggle="collapse" 
                                        href="#{{ attr[1].code }}">
                                        {{ attr[1].name }}<i class="fas fa-angle-down"></i>
                                    </a>
                                </div>
                                <div id="{{ attr[1].code }}" class="panel-collapse collapse my-1">
                                    <ul class="list-group">
                                        {% assign data = attr[1].code %}
                                        {% for item in attr[1].values %}
                                            {% if item.size > 0 %}
                                                <li class="list-group-item border-0">
                                                    <div class="custom-control custom-checkbox">
                                                        <input
                                                            id="{{ attr[1].code | url_encode}}-{{ forloop.index }}"
                                                            class="custom-control-input bs-collection-filter-input"
                                                            type="checkbox"
                                                            value="{{ item | url_encode }}"
                                                            data-filter="{{ attr[1].code | url_encode }}[]">
                                                        <label class="custom-control-label" for="{{ attr[1].code | url_encode }}-{{ forloop.index }}">
                                                            {{ item }}
                                                        </label>
                                                    </div>
                                                </li>
                                            {% endif %}
                                        {% endfor %}
                                    </ul>
                                </div>
                            </div>
                        {% endif %}
                    {% endif %}
                    {%assign flagAttr = false %}
                {%endfor%}
            </div>
        </form>
    </div>
</aside>
```

## Ocultar atributos en los filtros

Si existe algún atributo que no quieras mostrar 