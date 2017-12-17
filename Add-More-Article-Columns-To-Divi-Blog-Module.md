1.  Please add the following script to the** wp-admin>divi>theme options>Integration>Add code to the < head > of your blog**  option:

```
<script>

jQuery( document ).ready(function() {

jQuery('.et_pb_blog_grid').each(function(){

  let thisArticle = jQuery(this).find('article');
  
    jQuery(thisArticle).prependTo(this);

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
.blog-sidebar .et_pb_post:nth-child(4n+1) {
    clear: left;
}
}
```

Another solution:
```
@media only screen and ( min-width: 981px ) {
.et_pb_column .et_pb_blog_grid[data-columns]::before { content: '4 .column.size-1of4' !important;
}
.et_pb_column .column.size-1of4 {
width:24% !important;
margin-right:1%;
}}
```
