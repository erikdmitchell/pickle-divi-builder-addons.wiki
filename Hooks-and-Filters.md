## Posts Module

**Add custom meta query (if option selected in module)**

`apply_filters('pickle_divi_posts_module_custom_meta_query', $post_id_args, $this->shortcode_atts);`

_Eaxmple_
```
function pickle_divi_blog_posts_custom_meta_query($args, $shortcode_atts) {
	if ($shortcode_atts['post_type']!='blog_posts')
		return $args;
		
	if ($shortcode_atts['show_custom_meta_query']==='on') :
		$args['meta_query']=array(
			array(
				'key' => 'featured', 
				'value' => 1, 
				'compare' => '='
			)
		);
	endif;

	return $args;
}
add_filter('pickle_divi_posts_module_custom_meta_query', 'pickle_divi_blog_posts_custom_meta_query', 10, 2);
```

**Filter post ids args**

`apply_filters('pickle_divi_posts_module_get_post_ids_args', $args, $this);`

**Filter output**

`apply_filters('pickle_divi_posts_module_custom_output', $output, $content, $this);`