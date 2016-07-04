```
<script>

jQuery( document ).ready(function() {

jQuery('.FiveImages img').each(function(){

var imgSrc = jQuery(this).attr('src');

jQuery(this).hover(

function(){

var imgAlt = jQuery(this).attr('alt');

jQuery(this).attr('src', imgAlt);

},

function(){

jQuery(this).attr('src', imgSrc);

}

);
});
});

</script>
```