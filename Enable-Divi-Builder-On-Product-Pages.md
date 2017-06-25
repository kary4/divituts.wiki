```
function et_pb_extend_supported_post_types( $post_types ) {
$new_post_types = array( 'product' );

return array_merge( $post_types, $new_post_types );
}
add_filter( 'et_builder_post_types', 'et_pb_extend_supported_post_types' );
```