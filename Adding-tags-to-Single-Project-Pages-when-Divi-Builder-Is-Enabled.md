```
<?php if ( $is_page_builder_used ) : ?>
							<div class="container"><?php echo get_the_term_list( get_the_ID(), 'project_tag', '', ', ' ); ?></div>
						<?php endif; ?>
```