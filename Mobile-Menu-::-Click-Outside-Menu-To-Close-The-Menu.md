```
<script>
jQuery( document ).ready(function() {
jQuery('body').click(function(e){
    if ((jQuery('.mobile_nav.opened').length) && e.target.nodeName !="A") {
        jQuery('.mobile_menu_bar.mobile_menu_bar_toggle').trigger('click');
    }
});
}); 
</script> 

```


