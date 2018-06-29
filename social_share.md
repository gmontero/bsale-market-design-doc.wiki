```html
{% capture twitter_tweet%}Mira lo que encontré en {{ 'url' | site}} {{product.title}} a {{product.final_price | money_filter}} {{current_url}}{%endcapture%}
<div class="col-xs-12 product_buttons">
	<div class="row social-networks">
		<a href="https://www.facebook.com/sharer/sharer.php?u={{current_url}}" target="_blank"><i class="fa fa-facebook" aria-hidden="true"></i></a>
		<a href="https://twitter.com/intent/tweet?text={{twitter_tweet | escape}}" target="_blank"><i class="fa fa-twitter" aria-hidden="true"></i></a>
	</div>
</div>
```