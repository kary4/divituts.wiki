1. JS
```
<script>
jQuery( document ).ready(function() {
	setTimeout(function(){
			jQuery('.et_pb_section_video_bg').each(function() {
		jQuery(this).find('video').attr('controls',true);
	});
	},300);
}); 
</script>
```

2. CSS
```

.mejs-controls.mejs-offscreen {
    clip: inherit !important;
    clip-path: inherit !important;
	bottom: 23px;
	    opacity: 1 !important;
    display: flex !important;
}
```