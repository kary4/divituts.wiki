stop the looping at the end on the last frame

```
<script>

jQuery( document ).ready(function() {


jQuery('.et_pb_section_video_bg video').prop('loop', false);

jQuery('.et_pb_section_video_bg video').get(0).addEventListener('ended', function() {
this.currentTime = 100;
}, false);

});

</script>
```
Replace 100 with the end time of your video.

Stop at a certain time:
```
<script>

jQuery( document ).ready(function() {

jQuery('.et_pb_section_video_bg video').get(0).addEventListener("timeupdate", function(){
    if(this.currentTime >= 26) {
        this.pause();
    }
});


});

</script>
```