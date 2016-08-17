Firstly you need to add an additional css class to the section/row/module that you want to catch for fixed position. For ex. add **_fixed-position_**. Then add the following code to the Wp admin>Divi>Theme options>Integration>


```
<script>

jQuery( document ).ready(function() {

jQuery(window).scroll(function(){

if (jQuery(this).scrollTop()>200) {

jQuery('.fixed-position').addClass('fixed');

} else {

jQuery('.fixed-position').removeClass('fixed');

}

});

}); 

</script>
```

Next add the following code to the Custom CSS field in ePanel 
```
.fixed-module.fixed {
    position: fixed;
    top: 90px;
    z-index: 99999999;
    width: 100%;
}
```
