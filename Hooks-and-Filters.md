## Posts Module

**Add custom meta query (if option selected in module)**

`apply_filters('pickle_divi_posts_module_custom_meta_query', $post_id_args, $this->shortcode_atts)`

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

`apply_filters('pickle_divi_posts_module_get_post_ids_args', $args, $this)`

**Filter output**

`apply_filters('pickle_divi_posts_module_custom_output', $output, $content, $this)`

**Customize excerpt**

`apply_filters('pickle_divi_posts_module_excerpt', pickle_divi_excerpt_by_id($post_id, $excerpt_length, '', $more), $post_id, $excerpt_length, $more, $this)`

_Eaxmple_
```
function pickle_divi_posts_module_excerpt_event($excerpt, $post_id, $excerpt_length, $more, $module) {
	if ($module->shortcode_atts['post_type']!='event')
		return $excerpt;
		
	return get_field('excerpt', $post_id);
}
add_filter('pickle_divi_posts_module_excerpt', 'pickle_divi_posts_module_excerpt_event', 10, 5);
```

**Customize date**

`apply_filters('pickle_divi_posts_module_date', get_the_date($date_format, $post_id), $post_id, $date_format)
`

_Eaxmple_
```
function pickle_divi_posts_module_date_event($date, $post_id, $date_format) {
	if (get_post_type($post_id)!='event')
		return $date;
		
	return date($date_format, strtotime(get_field('start_date', $post_id)));
}
add_filter('pickle_divi_posts_module_date', 'pickle_divi_posts_module_date_event', 10, 3);
```