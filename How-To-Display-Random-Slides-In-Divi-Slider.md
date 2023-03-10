To display random slides in a slider:

```
<script type="text/javascript">
(function($) {
    $(document).ready(function(){
        var slides = document.querySelector('.random-slider .et_pb_slides');
        if (slides.children.length) {
            var randomSlide = slides.children[Math.floor(Math.random() * slides.children.length)];
            slides.innerHTML = "";
            slides.appendChild(randomSlide);
        }        
    });
})(jQuery);
</script>
```

```
<script type="text/javascript">
jQuery(document).ready(function(){
  var item = document.querySelector('.et_pb_slider .et_pb_slides');
  if(item!=null){
    for (var i = item.children.length; i >= 0; i--) {
      item.appendChild(item.children[Math.random() * i | 0]);
    }
  }
});
</script>
```