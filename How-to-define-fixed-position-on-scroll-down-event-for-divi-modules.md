Firstly you need to add an additional css class to the section/row/module that you want to catch for fixed position. For ex. add **_fixed-module_**
Open up footer.php file and right after
```<?php wp_footer(); ?>```
add this code

```
<script>

jQuery( document ).ready(function() {

jQuery(window).scroll(function(){

if (jQuery(this).scrollTop()>200) {

jQuery('#catalogmenu').addClass('fixed');

} else {

jQuery('#catalogmenu').removeClass('fixed');

}

});

}); 

</script>
```

next add the following code to the Custom CSS field in ePanel 
```
#catalogmenu.fixed {
    position: fixed;
    top: 90px;
    z-index: 9999999999999999;
    width: 100%;
}
```
