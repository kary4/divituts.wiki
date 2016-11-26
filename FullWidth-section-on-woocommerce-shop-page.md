Open up footer.php file and right after
[quote]<?php wp_footer(); ?>[/quote]
add this code

[quote]

<script>

jQuery( document ).ready(function() {

jQuery('.post-type-archive.post-type-archive-product .page-description .et_pb_section').prependTo('#main-content');

}); 

</script>

[/quote]
