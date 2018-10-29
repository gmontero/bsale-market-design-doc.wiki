* Se deben definir en la clase **social-network** los efectos **:hover** de los enlaces 
* Utiliza iconos de [font awesome](https://fontawesome.com/v4.7.0/icons/)

```html
{% capture twitter_tweet%}Mira lo que encontré en {{ 'url' | site}} {{product.title}} a {{product.final_price | money_filter}} {{current_url}}{%endcapture%}
<div class="col-xs-12">
   <div class="social-networks">
      <a href="https://www.facebook.com/sharer/sharer.php?u={{current_url}}" target="_blank">
         <i class="fa fa-facebook" aria-hidden="true"></i>
      </a>
      <a href="https://twitter.com/intent/tweet?text={{twitter_tweet | escape}}" target="_blank">
         <i class="fa fa-twitter" aria-hidden="true"></i>
      </a>
      <a href="http://pinterest.com/pin/create/button/?url={{current_url}}&media={{product.defaultImage | image_url: 'O'}}&description={{product.title}}{{' '}}{{product.description | strip_html}}" target="_blank" >
         <i class="fa fa-pinterest"></i>
      </a>
      <a href="https://plus.google.com/share?url={{current_url}}" target="_blank" >
         <i class="fa fa-google-plus" aria-hidden="true"></i>
      </a>
   </div>
</div>
```

### Facebook

```
<a href="https://www.facebook.com/sharer/sharer.php?u={{current_url}}" target="_blank">
   <i class="fa fa-facebook" aria-hidden="true"></i>
</a>
```

### Twitter

```
{% capture twitter_tweet%}Mira lo que encontré en {{ 'url' | site}} {{product.title}} a {{product.final_price | money_filter}} {{current_url}}{%endcapture%}
<a href="https://twitter.com/intent/tweet?text={{twitter_tweet | escape}}" target="_blank">
   <i class="fa fa-twitter" aria-hidden="true"></i>
</a>
```

### Pinterest

```
<a href="http://pinterest.com/pin/create/button/?url={{current_url}}&media={{product.defaultImage | image_url: 'O'}}&description={{product.title}}{{' '}}{{product.description | strip_html}}" target="_blank" >
         <i class="fa fa-pinterest"></i>
</a>
```

### Google +

```
<a href="https://plus.google.com/share?url={{current_url}}" target="_blank" >
   <i class="fa fa-google-plus" aria-hidden="true"></i>
</a>
```

### Whatsapp
```
{%capture wsp%} {{product.title}} {{ product.descripction }} {{ product.finalPrice | money_filter }} {{product.link}}{%endcapture%}
<a title="Compartir en Whatsapp" href="https://web.whatsapp.com/send?text={{wsp}}" target="_blank">
   <i class="fa fa-whatsapp"></i>
</a>
```

### Tumblr
```
<a title="Compartir en Tumblr" href="http://tumblr.com/widgets/share/tool?canonicalUrl={{current_url}}" target="_blank">
   <i class="fa fa-tumblr"></i>
</a>
```

## Te podría interesar
[[Agregar tus redes sociales]]