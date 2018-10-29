
## en la colección

```html
    <div class="img-square">
        <picture>
            <img src="{{col.image}}" alt="">
        </picture>
    </div>
```

## en css

```css
/*img cuadrada */
.img-square{
  width:100%;
  position:relative;
}
.img-square:after{
  content:"";
  display:block;
  padding-bottom:100%;
}
.img-square picture{
   position:absolute;
   width:100%;
   height:100%;
   overflow:hidden;
   display:flex;
   justify-content:center;
   align-items:center;  
}
.img-square  picture img{
  width:100%;
  height:100%;
  object-fit:contain;
  -o-object-fit:contain;
}
/* helper*/
/*imagen formato 4/3 */
.img-square.vertical:after{
  padding-bottom:75%;
}
/*imagen formato 3/4 */
.img-square.horizontal:after{
  padding-bottom:125%;
}

/*imagen formato cover (ocupa todo el espacio del cuadro) */
.img-square.cover picture img{
   object-fit:cover;
  -o-object-fit:cover;
}

/* internet explorer 10+ */
@media screen and (-ms-high-contrast: active), (-ms-high-contrast: none) {
  .img-square  picture {
    display:table-cell;
    align-items:center;
    vertical-align: middle;
  }
  .img-square  picture img{
    position:relative;
    width:100%;
    height:auto;
  }
}
```