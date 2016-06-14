Open up footer.php file and right after
[quote]<?php wp_footer(); ?>[/quote]
add this code

[quote]

<script>

jQuery( document ).ready(function() {

var getWindowHeight = jQuery(window).height();
jQuery('.et_pb_slider .et_pb_slide').css('height', getWindowHeight);

}); 

</script>

[/quote]
Let me know the result. 