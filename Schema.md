<sub><sup>[[Home]] > [[Componente]] > [[Componentes SEO]] > Schema</sup></sub>

Este componente permite que google pueda gestionar la información de tu sitio web, debe ir dentro del [[Componente Body]] 


```html
{% capture collection_description %} {{title}}: {%for product in collection%}{{product.tg_display_name}}{% if forloop.last%}.{%else%}, {%endif%}{%endfor%}{%endcapture%}
<script type="application/ld+json">
    {
        "@context": "http://schema.org/",
        "@graph": [
            {
                "@type": "Store",
      		    "name": "{{'name'|site}}",
      		    "description": "{{site.description}}.",
                "telephone": [{% for tel in site.contact_numbers %}"{{tel}}"{% unless forloop.last%},{%endunless%}{%endfor%}],
                "priceRange": "$$",
      		    "image": "{{ site.logo| image_url: 'O' }}",
                "address": {
                    {% comment %}//casamatris{% endcomment %}
                    "@type": "PostalAddress",
                    "addressCountry": "CL",
                    "streetAddress": "{{site.shop_address}}"
                }
                
            },
            {
                {% comment %}//empresa{% endcomment %}
      		    "@type": "Organization",
      		    "url": "{%if current_url contains https%}https{%else%}http{%endif%}://{{'url'| site}}",
      		    "logo": "{{site.logo}}",
      		    "contactPoint": [{
        		    "@type": "ContactPoint",
        		    "telephone": "{% for tel in site.contact_numbers %}{%if forloop.first%}{{tel}}{%endif%}{%endfor%}",
        		    "contactType": "customer service"
      		    }],
      		    "sameAs": [
                    {% for rrss in site.social_networks %}{% assign social_network = element[1] %}"{{ rrss.value }}"{%unless forloop.last%},{%endunless%}{%endfor%}
                ]
        	},
            {%if current_url contains '/product/' %}
                {
                    {% comment %}//producto{% endcomment %}
                    "@type": "Product",
                    "name": "{{ product.tg_display_name }}",
                    "description": "{{product.description | strip_html}}",
                    "image":[{% for i in images %}
                                "{{ i.imagen_url}}" {% if forloop.last %}{% else %},{% endif %}
                            {% endfor %}],
                    {% comment %}//image{% endcomment %}
                    "brand": {
                        "@type": "Thing",
                        "name": "{{ brand.br_name }}"
                    },
                    {% comment %}//brand{% endcomment %}
                    "SKU": [{% for v in variant %}
                                "{{v.sku}}"{% if forloop.last %}{% else %},{% endif %}
                            {% endfor %}],
                    {% comment %}//sku{% endcomment %}
                    "offers": {
                        "@type": "Offer",
                        "priceCurrency": "CLP",
                        "price": "{{ product.final_price}}",
                        "itemCondition": "http://schema.org/UsedCondition",
                        "availability": "http://schema.org/InStock",
                        "seller": {
                            "@type": "Organization",
                            "name": "{{ 'url' | site }}"
                        }{% comment %}//seller{% endcomment %}
                    }{% comment %}//offer{% endcomment %}
                },{
                    "@type": "BreadcrumbList",
                    "itemListElement": [
                        {
                            "@type": "ListItem",
                            "position": 1,
                            "item": {
                                "@id": "{%if current_url contains https%}https{%else%}http{%endif%}://{{'url'| site}}",
                                "name": "{{'url'| site}}"
                            }
                        },{
                            "@type": "ListItem",
                            "position": 2,
                            "item": {
                                {% if brand.br_name.size > 0 %}
                                    "@id": "{{brand.link}}",
                                    "name": "{{ brand.br_name }}"
                                {%else%}
                                    "@id": "{%if current_url contains https%}https{%else%}http{%endif%}://{{'url'| site}}/products",
                                    "name": "producto"
                                {%endif%}
                            }
                        },{
                            "@type": "ListItem",
                            "position": 3,
                            "item": {
                                "@id": "{{product.link}}",
                                "name": "{{title}}"
                            }
                        }
                    ]
                },{% comment %}//breadcrumblist{% endcomment %}
                {%else%}
                {
                    "@type": "BreadcrumbList",
                    "itemListElement": [
                        {
                            "@type": "ListItem",
                            "position": 1,
                            "item": {
                                "@id": "{%if current_url contains https%}https{%else%}http{%endif%}://{{'url'| site}}",
                                "name": "{{'url'| site}}"
                            }
                        },{
                            "@type": "ListItem",
                            "position": 2,
                            "item": {
                                "@id": "{{this.url}}",
                                "name": "{{title}}"
                            }
                        }
                    ]
                },
                {%endif%}
                {%if collection.size > 0 %}
                {
                    "@type": "ItemList",
                    "name": "{{title| replace: '"','&#34;'}}",
                    "description": "{%if collection.description.size > 0%}{{collection.description}}{%else%}{{collection_description}}{%endif%}",
                    "itemListElement": [
                        {% for col in collection %}
                            {
                                "@type": "listItem",
                                "position": "{{forloop.index + 1}}",
                                "item": {
                                    "@type": "product",
                                    "name": "{{col.tg_display_name | replace: '"','&#34;'}}",
                                    "url": "{%if current_url contains https%}https{%else%}http{%endif%}://{{'url'| site}}{{link}}#product-{{col.id}}",
                                    "image": "{{col.tg_url_image | image_url}}"
                                }
                            }
                            {% if forloop.last %}{% else %},{% endif %}
                        {% endfor %}
                    ]
                },
                {%endif%}
                {
        	        {% comment %}//busqueda{% endcomment %}
            	    "@type": "WebSite",
          		    "url": "{%if current_url contains https%}https{%else%}http{%endif%}://{{'url'| site}}",
          		    "potentialAction": {
           			    "@type": "SearchAction",
            			"target": "{%if current_url contains https%}https{%else%}http{%endif%}://{{'url'| site}}/search?search_text={search_term_string}",
            		    "query-input": "required name=search_term_string"
                    }
                }
        ]{% comment %}//@graph{% endcomment %}
    }
</script>
```