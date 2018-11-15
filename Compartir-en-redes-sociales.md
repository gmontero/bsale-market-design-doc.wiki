| template | iconos | 
| -------- | ------ |
| _viejos_ | _[font awesome 4](https://fontawesome.com/v4.7.0/icons/)_ |
| **nuevos** | **[font awesome 5](https://fontawesome.com/)** |

# Redes Soportadas
* [[facebook | Compartir-en-redes-sociales#facebook]]
* [[twitter | Compartir-en-redes-sociales#twitter]]
* [[pinterest | Compartir-en-redes-sociales#pinterest]]
* [[google | Compartir-en-redes-sociales#google-]]
* [[tumblr | Compartir-en-redes-sociales#tumblr]]
* [[linkedin | Compartir-en-redes-sociales#linkedin]]



## Facebook

### Font awesome 4
```html
<a href="https://www.facebook.com/sharer/sharer.php?u={{current_url}}" target="_blank rel="external nofollow">
   <i class="fa fa-facebook" aria-hidden="true"></i>
</a>
```

### Font awesome 5
```html
<a href="https://www.facebook.com/sharer/sharer.php?u={{current_url}}" target="_blank rel="external nofollow">
   <i class="fab fa-facebook" aria-hidden="true"></i>
</a>
```

### Twitter

### Font awesome 4
```html
{% capture twitter_tweet%}Mira lo que encontré en {{ 'url' | site}} {{product.title}} a {{product.final_price | money_filter}} {{current_url}}{%endcapture%}
<a href="https://twitter.com/intent/tweet?text={{twitter_tweet | escape}}" target="_blank" rel="external nofollow">
   <i class="fa fa-twitter" aria-hidden="true"></i>
</a>
```
### Font awesome 5
```html
{% capture twitter_tweet%}Mira lo que encontré en {{ 'url' | site}} {{product.title}} a {{product.final_price | money_filter}} {{current_url}}{%endcapture%}
<a href="https://twitter.com/intent/tweet?text={{twitter_tweet | escape}}" target="_blank" rel="external nofollow">
   <i class="fab fa-twitter" aria-hidden="true"></i>
</a>
```
#

## Pinterest

### Font awesome 4
```html
<a href="http://pinterest.com/pin/create/button/?url={{current_url}}&media={{product.defaultImage | image_url: 'O'}}&description={{product.title}}{{' '}}{{product.description | strip_html}}" target="_blank" rel="external nofollow">
         <i class="fa fa-pinterest"></i>
</a>
```
### Font awesome 5
```html
<a href="http://pinterest.com/pin/create/button/?url={{current_url}}&media={{product.defaultImage | image_url: 'O'}}&description={{product.title}}{{' '}}{{product.description | strip_html}}" target="_blank" rel="external nofollow">
         <i class="fab fa-pinterest"></i>
</a>
```

## Google +

### Font awesome 4
```html
<a href="https://plus.google.com/share?url={{current_url}}" target="_blank" rel="external nofollow" >
   <i class="fa fa-google-plus" aria-hidden="true"></i>
</a>
```

### Font awesome 5
```html
<a href="https://plus.google.com/share?url={{current_url}}" target="_blank" rel="external nofollow" >
   <i class="fab fa-google-plus" aria-hidden="true"></i>
</a>
```

## Whatsapp

### Font awesome 4
```html
{%capture wsp%}{{product.title}} {{ product.descripction }} {{ product.finalPrice | money_filter }} {{product.link}}{%endcapture%}
<a title="Compartir en Whatsapp" href="https://web.whatsapp.com/send?text={{wsp}}" target="_blank" rel="external nofollow">
   <i class="fa fa-whatsapp"></i>
</a>
```
### Font awesome 5
```html
{%capture wsp%}{{product.title}} {{ product.descripction }} {{ product.finalPrice | money_filter }} {{product.link}}{%endcapture%}
<a title="Compartir en Whatsapp" href="https://web.whatsapp.com/send?text={{wsp}}" target="_blank" rel="external nofollow">
   <i class="fab fa-whatsapp"></i>
</a>
```

## Tumblr

### Font awesome 4
```html
<a title="Compartir en Tumblr" href="http://tumblr.com/widgets/share/tool?canonicalUrl={{current_url}}" target="_blank" rel="external nofollow">
   <i class="fa fa-tumblr"></i>
</a>
```

### Font awesome 5
```html
<a title="Compartir en Tumblr" href="http://tumblr.com/widgets/share/tool?canonicalUrl={{current_url}}" target="_blank" rel="external nofollow">
   <i class="fab fa-tumblr"></i>
</a>
```

## Linkedin

### Font awesome 4
```html
<a title="Compatir en Linkedin" href="https://www.linkedin.com/cws/share?url={{current_url}}" target="_blank" rel="external nofollow">
   <i class="fa fa-linkedin"></i>
</a>
```

### Font awesome 5
```html
<a title="Compatir en Linkedin" href="https://www.linkedin.com/cws/share?url={{current_url}}" target="_blank" rel="external nofollow">
   <i class="fab fa-linkedin"></i>
</a>
```


## Te podría interesar
[[Agregar tus redes sociales]]