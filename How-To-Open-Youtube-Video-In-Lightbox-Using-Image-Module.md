1. Add an image module and define an image;
2. Add Youtube URL to the `Link URL:` option;
3. Add the following class to the image module: `popup-youtube`;
4. Add the following script to the wp-admin>divi>theme options>Integration>Add code to the < head > of your blog option:
```
<script>

jQuery( document ).ready(function() {

jQuery(document).ready(function() {
    jQuery('.popup-youtube a, .popup-vimeo, .popup-gmaps').magnificPopup({
        disableOn: 700,
        type: 'iframe',
        mainClass: 'mfp-fade',
        removalDelay: 160,
        preloader: false,

        fixedContentPos: false
    });
});

}); 

</script>
```
Video tutorial:
http://youtu.be/Ax0JBWz_7qc?hd=1