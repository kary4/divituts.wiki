1. Create a child theme or simply download it from here:
https://github.com/kary4/divituts/wiki/divi-child-theme 

2. In the child theme folder create a new folder, for example `includes` folder.
3. Now copy the `divi/includes/builder/module/image.php` file into the `child-theme/includes/` folder.
4. Rename the file to something else, for example: `custom-image.php`.
5. Open up the custom-image.php file and replace this code (the first line):
```
class ET_Builder_Module_Image extends ET_Builder_Module
```
with:
```
class Custom_ET_Builder_Module_Image extends ET_Builder_Module
```
6. Also search for this code:
```
$output = sprintf(
			'<span class="et_pb_image_wrap"><img src="%1$s" alt="%2$s"%3$s />%4$s</span>',
			esc_url( $src ),
			esc_attr( $alt ),
			( '' !== $title_text ? sprintf( ' title="%1$s"', esc_attr( $title_text ) ) : '' ),
			'on' === $is_overlay_applied ? $overlay_output : ''
		);
```
and replace with:
```
$output = sprintf(
			'<span class="et_pb_image_wrap"><img src="%1$s" alt="%2$s"%3$s />%4$s</span>',
			esc_url( $src ),
			get_post_meta( $attachment->ID, '_wp_attachment_image_alt', true ),
			( '' !== $title_text ? sprintf( ' title="%1$s"', esc_attr( $title_text ) ) : '' ),
			'on' === $is_overlay_applied ? $overlay_output : ''
		);
```
7. Next open up functions.php file in your child theme folder and add the following code at the very bottom:
```
function custom_image_setup() {
	get_template_part( 'includes/custom-image' );
	$custom-image = new Custom_ET_Builder_Module_Image();
	remove_shortcode( 'et_pb_image' );
	add_shortcode( 'et_pb_image', array( $custom-image, '_shortcode_callback' ) );
}
add_action( 'et_builder_ready', 'custom_image_setup' )
```