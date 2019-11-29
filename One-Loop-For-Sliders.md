```
<script>

jQuery( document ).ready(function() {

var i = 1;
var slides = jQuery('.one-loop .et_pb_slide').length;
var oneLoop = setInterval(function(){
	i++;
	if (i > slides) {
		clearInterval(oneLoop);
		return;
	}
	jQuery('.one-loop a.et-pb-arrow-next').trigger('click');
},6000);

}); 

</script>
```

Alternative method:
https://gist.github.com/lots0logs/b666186f25ebd7875cc7

```
<script>
(function($) {
	$(document).ready(function() {
		var $slider = $('.et_pb_slider');
		$slider.on('simple_slider_before_move_to', function(event, data) {

			var $slide = data.next_slide;
			if ($slide.is(':last-child')) {		
				$slider.addClass('et_slider_hovered');
				$slider.off('hover');
			}
		});
	});
})(jQuery);
</script>