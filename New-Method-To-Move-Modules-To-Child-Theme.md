function divi_custom_blog_class( $classlist ) {
    $classlist['et_pb_blog']['classname'] = 'custom_ET_Builder_Module_Blog';

    return $classlist;
}
add_filter( 'et_module_classes', 'divi_custom_blog_class' );