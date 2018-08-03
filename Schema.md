<sub><sup>[[Home]] > [[Componentes]] > [[Componentes SEO]] > Schema</sup></sub>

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
                    //casamatris
                    "@type": "PostalAddress",
                    "addressCountry": "CL",
                    "streetAddress": "{{site.shop_address}}"
                }
                
            },
            {
                //empresa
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
                    //producto
                    "@type": "Product",
                    "name": "{{ product.tg_display_name }}",
                    "description": "{{product.description | strip_html}}",
                    "image":[{% for i in images %}
                                "{{ i.imagen_url}}" {% if forloop.last %}{% else %},{% endif %}
                            {% endfor %}],
                    //image
                    "brand": {
                        "@type": "Thing",
                        "name": "{{ brand.br_name }}"
                    },
                    //brand
                    "SKU": [{% for v in variant %}
                                "{{v.sku}}"{% if forloop.last %}{% else %},{% endif %}
                            {% endfor %}],
                    //sku
                    "offers": {
                        "@type": "Offer",
                        "priceCurrency": "CLP",
                        "price": "{{ product.final_price}}",
                        "itemCondition": "http://schema.org/UsedCondition",
                        "availability": "http://schema.org/InStock",
                        "seller": {
                            "@type": "Organization",
                            "name": "{{ 'url' | site }}"
                        }//seller
                    }//offer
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
                },//breadcrumblist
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
        	        //busqueda
            	    "@type": "WebSite",
          		    "url": "{%if current_url contains https%}https{%else%}http{%endif%}://{{'url'| site}}",
          		    "potentialAction": {
           			    "@type": "SearchAction",
            			"target": "{%if current_url contains https%}https{%else%}http{%endif%}://{{'url'| site}}/search?search_text={search_term_string}",
            		    "query-input": "required name=search_term_string"
                    }
                }
        ]//@graph
    }
</script>
```