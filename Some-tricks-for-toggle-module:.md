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


All Accordion tabs closed by default:
```
<script>
jQuery(function($){
$('.et_pb_accordion .et_pb_toggle_open').addClass('et_pb_toggle_close').removeClass('et_pb_toggle_open');

$('.et_pb_accordion .et_pb_toggle').click(function() {
$this = $(this);
setTimeout(function(){
$this.closest('.et_pb_accordion').removeClass('et_pb_accordion_toggling');
},700);
});
});
</script>
```