<sub><sup>[[Home]] > [[Componente]] > [[Componentes SEO]] > Schema</sup></sub>

Este componente permite que google pueda gestionar la información de tu sitio web, debe ir dentro del [[Componente Body]] 

## Versión Marzo 2020

```
<script>
    {{variant | json_encode}}
</script>
{% capture collection_description %} {{title}}: {%for product in collection%}{{product.tg_display_name}}{% if forloop.last%}.{%else%}, {%endif%}{%endfor%}{%endcapture%}
<script type="application/ld+json">
    {
    "@context": "http://schema.org/",
    "@graph": [
        {
            "@type": "Store",
            "name": "{{site.name | replace: '"','&#34;'}}",
            "description": "{{site.description | replace: '"','&#34;'}}.",
                "telephone": [{% for tel in site.contact_numbers %}"{{tel}}"{% unless forloop.last%},{%endunless%}{%endfor%}],
            "priceRange": "$$",
            "image": "{{ site.logo| image_url: 'O' }}",
            "address": {
                "@type": "PostalAddress",
                "addressCountry": "{% if site.currency.isoCode == "CLP" %}CL{%else%}PE{%endif%}",
                "streetAddress": "{{site.shop_address}}"
            }
        },{
            "@type": "Organization",
            "url": "{{canonical_url}}",
            "logo": "{{site.logo}}",
            "contactPoint": [{
                "@type": "ContactPoint",
                "telephone": "{% for tel in site.contact_numbers %}{%if forloop.first%}{{tel}}{%endif%}{%endfor%}",
                "contactType": "customer service"
            }]
        },
        {%if current_url contains '/product/' %}
        {% comment %}
        {
            "@type": "Product",
            {% if brand.br_name %}"brand": {"@type": "Thing", "name": "{{ brand.br_name | replace: '"','&#34;'}}"},{% endif %}
            "name": "{{ product.title | replace: '"','&#34;' }}",
            "description": "{% if product.description.size > 0 %}{{product.description | strip_html | replace: '"','&#34;'}}{%else%}{{ product.title | replace: '"','&#34;' }}{%endif%}",
            "url": "{{product.link}}",
            "image":[{% for i in images %}"{{ i.imagen_url}}" {%unless forloop.last%},{%endunless%}{% endfor %}],
            "sku": [{% for v in variant %}"{{v.sku}}"{% if forloop.last %}{% else %},{% endif %}{% endfor %}],
            "offers": {
                
                {% if variant.size > 1  and variant.first.finalPrice != variant.last.finalPrice %}
                    "@type": "AggregateOffer",
                    "lowPrice":"{{variant.first.finalPrice}}",
                    "highPrice":"{{variant.last.finalPrice}}",
                    "offerCount": "{{variant.size}}",
                {% else %}
                    "@type": "Offer",
                    "price": "{{variant.first.finalPrice}}",
                {% endif %}
                
                "priceCurrency": "{{site.currency.isoCode}}",
                "priceValidUntil": "{{'today' | date: '%Y%m%d'}}",
                "itemCondition": "https://schema.org/NewCondition",
                
                {% assign st  = product.id  | get_product_stock %}
                {% assign ste = false %}
                {% for v in variant %}
                    {% if v.allowNegativeStock > 0 %}{% assign ste = true %}{% break %}{% endif %}
                    {% if v.unlimitedStock     > 0 %}{% assign ste = true %}{% break %}{% endif %}
                {% endfor %}
                "availability": {% if st > 0 or ste == true %}"https://schema.org/InStock"{%else%}"https://schema.org/OutOfStock"{%endif%},
                
                "url": "{{product.link}}",
                "seller": {"@type": "Organization","name": "{{ site.name | replace: '"','&#34;' }}","url": "{{canonical_url}}"}
            }
            
        },
        {% endcomment %}
            
            
        {% for var in variant %}
            {
                {% assign _name = product.title | append:" "| append: var.title | replace: '"','&#34;' %}
                {% assign _brand = brand.br_name | replace: '"','&#34;' %}
                "@type": "Product",
                {% if brand.br_name %}"brand": {"@type": "Thing", "name": "{{_brand}}"},{% endif %}
                "name": "{{_name}}",
                "description": "{% if product.description.size > 0 %}{{product.description | strip_html | replace: '"','&#34;'}}{%else%}{{_name}} {{_brand}} {%endif%}",
                "url": "{{current_url}}",
                "sku": "{{var.sku}}",
                "image":[{% for i in images %}"{{i.href}}"{% unless forloop.last %},{% endunless %}{%endfor%}],
                "offers":{
                    "@type": "Offer",
                    "itemCondition": "https://schema.org/NewCondition",
                    "availability" : {% if var.allowNegativeStock > 0 or var.unlimitedStock > 0 %}"https://schema.org/InStock"{% else %} {% assign st =  var.id | get_stock_variant %}{% if st > 0 %}"https://schema.org/InStock"{%else%}"https://schema.org/OutOfStock"{%endif%}{%endif%},
                    "price": {{ var.finalPrice }},
                    "priceCurrency": "{{site.currency.isoCode}}",
                    "priceValidUntil": "{{'today' | date: '%Y%m%d' | plus: 1}}",
                    "priceSpecification": [{
                        "@type":  "PriceSpecification",
                        "priceCurrency": "{{site.currency.isoCode}}",
                        "price": {{var.finalPrice}},
                        "valueAddedTaxIncluded": "http://schema.org/True"
                    }],
                    "seller": {"@type": "Organization","name": "{{ site.name | replace: '"','&#34;' }}","url": "{{canonical_url}}"},
                    "url": "{{current_url}}"
                }
            },
        {% endfor %}
        
        
        {
            "@type": "BreadcrumbList",
            "itemListElement": [
            {% if brand.size > 0 %}
                {
                    "@type": "ListItem",
                    "position": 1,
                    "item": {
                        "@id": "{{brand.link}}",
                        "name": "{{ brand.br_name | replace: '"','&#34;'}}"
                    }
                },{
                    "@type": "ListItem",
                    "position": 2,
                    "item": {
                        "@id": "{{product.link}}",
                        "name": "{{title | replace: '"','&#34;'}}"
                    }
                }
            {% else %}
                {
                    "@type": "ListItem",
                    "position": 1,
                    "item": {
                        "@id": "{{product.link}}",
                        "name": "{{product.title | replace: '"','&#34;'}}"
                    }
                }
            {% endif %}
            ]
        },
        {% elsif current_url contains '/collection/' or current_url contains '/brand/' %}
        {
            "@type": "ItemList",
            "name": "{{ title | replace: '"','&#34;'}}",
            "description": "{%if collection.description.size > 0%}{{collection.description | strip_html | replace: '"','&#34;'}}{%else%}{{collection_description | strip_html | replace: '"','&#34;' }}{%endif%}",
            "itemListElement": [
            {% for product in collection %}
                {
                    "@type": "listItem",
                    "position": "{{forloop.index}}",
                    "item": {
                        "@type": "product",
                        "name": "{{product.title | replace: '"','&#34;'}}",
                        "url": "{{canonical_url}}{{link}}#product-{{product.id}}",
                        "image": "{{product.defaultImage| image_url}}",
                        "description": "{% if product.description.size > 0 %}{{product.description | strip_html | replace: '"','&#34;'}}{%else%}{{product.title | replace: '"','&#34;'}} {{product.finalPrice | money_filter}} {%endif%}",
                        {% if product.brand.name %}
                            "brand": {
                            "@type": "Thing",
                            "name": "{{product.brand.name | replace: '"','&#34;'}}"
                            },
                        {% endif %}
                        "offers": {
                            "@type": "Offer",
                            "priceCurrency": "{{site.currency.isoCode}}",
                            "price": "{{ product.finalPrice}}",
                            "priceValidUntil": "{{'today' | date: '%Y%m%d'}}",
                            "itemCondition": "https://schema.org/NewCondition",
                            "availability": "https://schema.org/InStock",
                            "url": "{{product.link}}",
                            "seller": {
                                "@type": "Organization",
                                "name": "{{ site.name | replace: '"','&#34;'}}",
                                "url": "{{canonical_url}}"
                            }
                        }
                    }
                }{%unless forloop.last%},{%endunless%}
            {% endfor %}
            ]
        },{
            "@type": "BreadcrumbList",
            "itemListElement": [
                {
                    "@type": "ListItem",
                    "position": 1,
                    "item": {
                        "@id": "{{collection.link}}",
                        "name": "{{title | replace: '"','&#34;'}}"
                    }
                }
            ]
        },
        {% elsif current_url contains '/article/' %}
        {
            "@type": "NewsArticle",
            "mainEntityOfPage": {
                "@type": "WebPage",
                "@id": "{{article.link}}"
            },
            "headline": "{{article.title | replace: '"','&#34;'}}",
            "image": ["{%if article.image %} {{article.image}} {%else%} {{site.logo}} {%endif%}"],
            "datePublished": "{{article.created | date: "%Y-%m-%d %H:%M" }}",
            "dateModified": "{{article.modify_date | date: "%Y-%m-%d %H:%M"}}",
            "author": {
                "@type": "Person",
                "name": "{{site.name | replace: '"','&#34;'}}"
            },
            "publisher": {
                "@type": "Organization",
                "name": "{{site.name | replace: '"','&#34;'}}",
                "logo": {
                    "@type": "ImageObject",
                    "url": "{{site.logo}}"
                }
            },
            "description": "{{article.content | strip_html | replace: '"','&#34;' | truncate: 100, "..."}}"
        },{
            "@type": "BreadcrumbList",
            "itemListElement": [
                {
                    "@type": "ListItem",
                    "position": 1,
                    "item": {
                        "@id": "{{canonical_url}}/blog",
                        "name": "Blog"
                    }
                },{
                    "@type": "ListItem",
                    "position": 2,
                    "item": {
                        "@id": "{{article.link}}",
                        "name": "{{title | replace: '"','&#34;'}}"
                    }
                }
            ]
        },
        {% elsif current_url.size > canonical_url.size %}
        {
            "@type": "BreadcrumbList",
            "itemListElement": [
                {
                    "@type": "ListItem",
                    "position": 1,
                    "item": {
                        "@id": "{{this.link}}",
                        "name": "{{ title | replace: '"','&#34;'}}"
                    }
                }
            ]
        },
        {%endif%}
        {
            "@type": "WebSite",
            "url": "{{canonical_url}}",
            "potentialAction": {
                "@type": "SearchAction",
                "target": "{{canonical_url}}/search?search_text={search_term_string}",
                "query-input": "required name=search_term_string"
            }
        }
    ]
    }



</script>
```

#### versión noviembre 2019
```django
{% capture collection_description %} {{title}}: {%for product in collection%}{{product.tg_display_name}}{% if forloop.last%}.{%else%}, {%endif%}{%endfor%}{%endcapture%}
{% capture schema %}
    {
        "@context": "http://schema.org/",
        "@graph": [
            {
                "@type": "Store",
                "name": "{{site.name | replace: '"','\"'}}",
                "description": "{{site.description | replace: '"','\"'}}.",
		        "telephone": [{% for tel in site.contact_numbers %}"{{tel}}"{% unless forloop.last%},{%endunless%}{%endfor%}],
                "priceRange": "$$",
                "image": "{{ site.logo| image_url: 'O' }}",
                "address": {
                    "@type": "PostalAddress",
                    "addressCountry": "{% if site.currency.isoCode == "CLP" %}CL{%else%}PE{%endif%}",
                    "streetAddress": "{{site.shop_address}}"
                }
            },
            {
                "@type": "Organization",
                "url": "{{canonical_url}}",
                "logo": "{{site.logo}}",
                "contactPoint": [{
                    "@type": "ContactPoint",
                    "telephone": "{% for tel in site.contact_numbers %}{%if forloop.first%}{{tel}}{%endif%}{%endfor%}",
                    "contactType": "customer service"
                }],
                "sameAs": [
                    {% for rrss in site.social_networks %}
                        {% assign social_network = element[1] %}
                        "{{ rrss.value }}"{%unless forloop.last%},{%endunless%}
                    {%endfor%}
                ]
            },
            {%if current_url contains '/product/' %}
                {

                    "@type": "Product",
                    "name": "{{ product.title | replace: '"','\"' }}",
                    "description": "{{product.description | strip_html | replace: '"','\"'}}",
                    "url": "{{product.link}}",
                    "image":[
                        {% for i in images %}
                            "{{ i.imagen_url}}" {%unless forloop.last%},{%endunless%}
                        {% endfor %}
                    ],
                    {% if brand.br_name %}
                        "brand": {
                            "@type": "Thing",
                            "name": "{{ brand.br_name | replace: '"','\"'}}"
                        },
                    {% endif %}
                    "sku": [
                        {% for v in variant %}
                            "{{v.sku}}"{% if forloop.last %}{% else %},{% endif %}
                        {% endfor %}
                    ],
                    "offers": {
                        "@type": "Offer",
                        "priceCurrency": "{{site.currency.isoCode}}",
                        "price": "{{ product.final_price}}",
                        "priceValidUntil": "{{'today' | date: '%Y%m%d'}}",
                        "itemCondition": "https://schema.org/NewCondition",
                            {% assign st = product.id | get_stock_product %}
                            {% assign ste = false %}
                            {% for v in variant %}
                                {% if v.allowNegativeStock == 1%}
                                    {% assign ste = true %}
                                    {%break%}
                                {% elsif v.unlimitedStock == 1 %}
                                    {% assign ste = true %}
                                    {%break%}
                                {% endif %}
                            {% endfor %}
                        {% if st > 0 or ste %}
                            "availability": "https://schema.org/InStock",
                        {%else%}
                            "availability": "https://schema.org/OutOfStock",
                        {%endif%}
                        "url": "{{product.link}}",
                        "seller": {
                            "@type": "Organization",
                            "name": "{{ site.name | replace: '"','\"' }}",
                            "url": "{{canonical_url}}"
                        }
                    }
                },{
                    "@type": "BreadcrumbList",
                    "itemListElement": [
                        {% if brand.size > 0 %}
                            {
                                "@type": "ListItem",
                                "position": 1,
                                "item": {
                                    "@id": "{{brand.link}}",
                                    "name": "{{ brand.br_name | replace: '"','\"'}}"
                                }
                            },{
                                "@type": "ListItem",
                                "position": 2,
                                "item": {
                                    "@id": "{{product.link}}",
                                    "name": "{{title | replace: '"','\"'}}"
                                }
                            }
                        {% else %}
                            {
                                "@type": "ListItem",
                                "position": 1,
                                "item": {
                                    "@id": "{{product.link}}",
                                    "name": "{{product.title | replace: '"','\"'}}"
                                }
                            }
                        {% endif %}
                    ]
                },
                {% if product.videoUrl %}
                {
                    "@type": "VideoObject",
                    "name": "{{product.title | replace: '"','\"'}}",
                    "description": "video {{product.title}} {{product.videoUrl.size}}",
                    "thumbnailUrl": [{% for i in images %}
                            "{{ i.imagen_url}}" {%unless forloop.last%},{%endunless%}
                        {% endfor %}],
                    "embedUrl": "{{product.videoUrl}}",
                    "uploadDate": "{{'today' | date: '%Y%m%d'}}"
                },
                {% endif %}
            {% elsif current_url contains '/collection/' or current_url contains '/brand/' %}
                {
                    "@type": "ItemList",
                    "name": "{{ title | replace: '"','\"'}}",
                    "description": "{%if collection.description.size > 0%}{{collection.description | strip_html | replace: '"','\"'}}{%else%}{{collection_description | strip_html | replace: '"','\"' }}{%endif%}",
                    "itemListElement": [
                        {% for product in collection %}
                            {
                                "@type": "listItem",
                                "position": "{{forloop.index}}",
                                "item": {
                                    "@type": "product",
                                    "name": "{{product.title | replace: '"','\"'}}",
                                    "url": "{{canonical_url}}{{link}}#product-{{product.id}}",
                                    "image": "{{product.defaultImage| image_url}}",
                                    "description": "{% if product.description.size > 0 %}{{product.description | strip_html | replace: '"','\"'}}{%else%}{{product.title | replace: '"','\"'}} {{product.finalPrice | money_filter}} {%endif%}",
                                    "brand": {
                                        "@type": "Thing",
                                        "name": "{{product.brand.name | replace: '"','\"'}}"
                                    },
                                    "offers": {
                                        "@type": "Offer",
                                        "priceCurrency": "{{site.currency.isoCode}}",
                                        "price": "{{ product.finalPrice}}",
                                        "priceValidUntil": "{{'today' | date: '%Y%m%d'}}",
                                        "itemCondition": "https://schema.org/NewCondition",
                                        "availability": "https://schema.org/InStock",
                                        "url": "{{product.link}}",
                                        "seller": {
                                            "@type": "Organization",
                                            "name": "{{ site.name | replace: '"','\"'}}",
                                            "url": "{{canonical_url}}"
                                        }
                                    }
                                }
                            }{%unless forloop.last%},{%endunless%}
                        {% endfor %}
                    ]
                },{
                    "@type": "BreadcrumbList",
                    "itemListElement": [
                                    {
                                        "@type": "ListItem",
                                        "position": 1,
                                        "item": {
                                            "@id": "{{collection.link}}",
                                            "name": "{{title | replace: '"','\"'}}"
                                        }
                                    }
                    ]
                },
            {% elsif current_url contains '/article/' %}
                {
                    "@type": "NewsArticle",
                    "mainEntityOfPage": {
                        "@type": "WebPage",
                        "@id": "{{article.link}}"
                    },
                    "headline": "{{article.title | replace: '"','\"'}}",
                    "image": [
                        "{%if article.image %} {{article.image}} {%else%} {{site.logo}} {%endif%}"
                    ],
                    "datePublished": "{{article.created | date: "%Y-%m-%d %H:%M" }}",
                    "dateModified": "{{article.modify_date | date: "%Y-%m-%d %H:%M"}}",
                    "author": {
                        "@type": "Person",
                        "name": "{{site.name | replace: '"','\"'}}"
                    },
                    "publisher": {
                        "@type": "Organization",
                        "name": "{{site.name | replace: '"','\"'}}",
                        "logo": {
                            "@type": "ImageObject",
                            "url": "{{site.logo}}"
                        }
                    },
                    "description": "{{article.content | strip_html | replace: '"','\"' | truncate: 100, "..."}}"
                },{
                    "@type": "BreadcrumbList",
                    "itemListElement": [
                        {
                            "@type": "ListItem",
                            "position": 1,
                            "item": {
                                "@id": "{{canonical_url}}/blog",
                                "name": "Blog"
                            }
                        },{
                            "@type": "ListItem",
                            "position": 2,
                            "item": {
                                "@id": "{{article.link}}",
                                "name": "{{title | replace: '"','\"'}}"
                            }
                        }
                    ]
                },
            {% elsif current_url.size > canonical_url.size %}
                {
                    "@type": "BreadcrumbList",
                    "itemListElement": [
                        {
                            "@type": "ListItem",
                            "position": 1,
                            "item": {
                                "@id": "{{this.link}}",
                                "name": "{{ title | replace: '"','\"'}}"
                            }
                        }
                    ]
                },
            {%endif%}
            {
                "@type": "WebSite",
                "url": "{{canonical_url}}",
                "potentialAction": {
                    "@type": "SearchAction",
                    "target": "{{canonical_url}}/search?search_text={search_term_string}",
                    "query-input": "required name=search_term_string"
                }
            }
        ]
    }
{%endcapture%}
<script type="application/ld+json">
    {{ schema | strip_newlines }}
</script>
```