 Please add the following script to the [b]wp-admin>divi>theme options>Integration>Add code to the < head > of your blog [/b]option:

```
<script>

jQuery( document ).ready(function() {

<script type="text/javascript">
(function($) {

$(window).load(function() {
$('.fluid-width-video-wrapper').each(function() {
var $iframe = $(this).find('iframe'),
$src = $iframe.attr('src'),
$autoplay = $src + '&amp;autoplay=1';

$iframe.attr('src', $autoplay);
});	
});

})(jQuery);
</script>

}); 

</script>
```
In the code above the parameter value is `&amp;autoplay=1`. You can add more parameters to the string. Check all the available options here:
https://developers.google.com/youtube/player_parameters
Let me know the result. 