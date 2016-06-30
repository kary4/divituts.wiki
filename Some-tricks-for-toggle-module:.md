Close all opened toggle boxes when you click any toggle:

Open up footer.php file and right after
```
<?php wp_footer(); ?>
```
add this code

```

<script>

jQuery( document ).ready(function() {


jQuery('.et_pb_toggle_title').click(function(){

jQuery('.et_pb_toggle_open .et_pb_toggle_title').trigger('click');

}); 

</script>

```
Let me know the result. 