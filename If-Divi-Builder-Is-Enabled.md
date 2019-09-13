1- Visual Builder: et_fb_enabled() only valid inside builder environment. If you’re checking things outside builder area, use et_core_is_fb_enabled() instead.
2- Back-end Builder: et_pb_is_pagebuilder_used() && !et_builder_bfb_enabled() && is_admin()
3- Back-end Front-end Builder: et_builder_bfb_enabled()
4- Front-end: et_pb_is_pagebuilder_used() && !is_admin()