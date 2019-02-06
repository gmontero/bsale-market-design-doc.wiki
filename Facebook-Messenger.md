## Enlace a facebook messenger

```html
<a data-fb-user="https://www.facebook.com/bsalews/"
   rel="nofollow noopener noreferrer"
   target="_black">
  chat
</a>
<script>
(function(){
  try{
    var fbUser = document.querySelector('a[data-fb-user]');
    var fbUserLink = fbUser.attributes["data-fb-user"].nodeValue
    var link = fbUserLink.substring(fbUserLink.indexOf(".com/")+5,fbUserLink.length-1)

    /* evalua dispositivo*/
    if(navigator.userAgent.toLowerCase().indexOf('mobile') > -1 ){
      fbUser.href = "https://m.me/"+ link;
    }else{
      fbUser.href = 'https://www.facebook.com/messages/t/'+ link;
    }
  }catch(ex){
    console.log(ex.Message);
  }
})()
</script>
```

## Facebook Messenger en la página

```
 P R O X I M A M E N T E...
```