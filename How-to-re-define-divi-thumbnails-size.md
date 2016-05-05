If you want to change the default image size for Divi Blog Modules then add the following code to the functions.php file in your child theme folder:

```
function custom_et_pb_blog_image_width () {return 100;} //define your own width value
function custom_et_pb_blog_image_height () {return 100;} //define your own height value

add_filter('et_pb_blog_image_width', 'custom_et_pb_blog_image_width');
add_filter('et_pb_blog_image_height', 'custom_et_pb_blog_image_height');
```

to change the default image size for Divi single post pages:

```
function custom_et_pb_index_blog_image_width () {return 100;} //define your own width value
function custom_et_pb_index_blog_image_height () {return 100;} //define your own height value

add_filter('et_pb_index_blog_image_width', 'custom_et_pb_index_blog_image_width');
add_filter('et_pb_index_blog_image_height', 'custom_et_pb_index_blog_image_height');
```

to change the default image size for Divi portfolio module:

```
function custom_et_pb_portfolio_image_width () {return 100;} //define your own width value
function custom_et_pb_portfolio_image_height () {return 100;} //define your own height value

add_filter('et_pb_portfolio_image_width', 'custom_et_pb_portfolio_image_width');
add_filter('et_pb_portfolio_image_height', 'custom_et_pb_portfolio_image_height');
```

to change the default image size for Divi gallery module:

```
function custom_et_pb_gallery_image_width () {return 400;} //define your own width value
function custom_et_pb_gallery_image_height () {return 100;} //define your own height value

add_filter('et_pb_gallery_image_width', 'custom_et_pb_gallery_image_width');
add_filter('et_pb_gallery_image_height', 'custom_et_pb_gallery_image_height');
```