Open up footer.php file and right after
```
<?php wp_footer(); ?>
```
add this code

```

<script>

jQuery( document ).ready(function() {

function replace_logo_small_screens () {

if (jQuery(this).width()<1024) {

jQuery('#logo').attr('src','#MOBILE_IMAGE_VERSION');

} else {

jQuery('#logo').attr('src','#DESKTOP_IMAGE_VERSION');

}

}

replace_logo_small_screens ();

jQuery(window).resize(function(){

replace_logo_small_screens ();

});

});

</script>

```

In the code above replace the **#SMALLER IMAGE VERSION** and **#DESKTOP_IMAGE_VERSION** with image urls that you can copy in under wp-admin>media library. 