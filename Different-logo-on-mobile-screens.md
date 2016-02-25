Open up footer.php file and right after
[quote]<?php wp_footer(); ?>[/quote]
add this code

[quote]

<script>

jQuery( document ).ready(function() {

function replace_logo_small_screens () {

if (jQuery(this).width()<1024) {

jQuery('#logo').attr('src','#SMALLER IMAGE VERSION');

} else {

jQuery('#logo').attr('src','http://argonnetraining.com/wp-content/uploads/2016/02/toplogo2.jpg');

}

}

replace_logo_small_screens ();

jQuery(window).resize(function(){

replace_logo_small_screens ();

});

});

</script>

[/quote]
let me know the result   