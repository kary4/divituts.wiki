1. Open up footer.php file and right after
[quote]<?php wp_footer(); ?>[/quote]
add this code

[quote]

<script>

jQuery( document ).ready(function() {

jQuery('.et_pb_slide').each(function () {

  var getURL = jQuery(this).find('.et_pb_more_button ');
  var theURL = '<a href=' + getURL + '></a>';
  var getSlideImage = jQuery(this).find('.et_pb_slide_image img');
  jQuery(getSlideImage).wrap(theURL);

});


}); 

</script>

[/quote]

