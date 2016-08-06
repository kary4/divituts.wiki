Open up footer.php file and right after
[quote]<?php wp_footer(); ?>[/quote]
add this code

```

<script>

jQuery( document ).ready(function() {
(function() {
  
  var getLogo = jQuery('#main-header:not(.et-fixed-header) #logo').attr('src');
  
  jQuery(window).scroll(function(){
  
    jQuery('#main-header:not(.et-fixed-header) #logo').attr('src', getLogo);
  
    jQuery('#main-header.et-fixed-header #logo').attr('src', 'LOGO_TEXT_VERSION');
    
  });
 
 
})()

});

</script>

```
