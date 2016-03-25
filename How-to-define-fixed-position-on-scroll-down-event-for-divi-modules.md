Open up footer.php file and right after
[quote]<?php wp_footer(); ?>[/quote]
add this code

[quote]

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

[/quote]

2. Add the following code to the Custom CSS field in ePanel 
[quote]
#catalogmenu.fixed {
    position: fixed;
    top: 90px;
    z-index: 9999999999999999;
    width: 100%;
}

[/quote]

