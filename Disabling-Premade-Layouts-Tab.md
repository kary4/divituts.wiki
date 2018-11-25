Please add the following code to the `functions.php` file in your child theme folder:
```
add_action('admin_head', 'my_custom_fonts');

function my_custom_fonts() {
  echo '<style>
   li.et-fb-settings-options_tab_modules_all.et-fb-settings-tabs-nav-item:first-child {
    display: none !important;
}
ul.et-pb-options-tabs-links.et-pb-saved-modules-switcher li.et-pb-new-module {
    display: none !important;
}
  </style>';
}
```