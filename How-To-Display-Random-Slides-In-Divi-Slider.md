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