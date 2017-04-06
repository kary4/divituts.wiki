1.  Please add the following script to the** wp-admin>divi>theme options>Integration>Add code to the < head > of your blog**  option:

```
<script>

jQuery( document ).ready(function() {

jQuery('.et_pb_blog_grid').each(function(){

  let thisArticle = jQuery(this).find('article');
  
  jQuery(thisArticle).appendTo(this);

});

}); 

</script>
```

2. Add the following code to the Custom CSS field under Wp-admin>Theme options>Custom CSS field
```
@media screen and (min-width: 981px) {
.et_pb_blog_grid[data-columns] .et_pb_post {
    opacity: 1 !important;
    width: 23%;
    float: left;
    margin-right: 2%;
}
}
```
