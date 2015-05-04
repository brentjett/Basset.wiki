Basset child themes can create a file called config.json in their root which basset will look for and read if found. 
Here's an example of a config.json file.

    {
        "theme_supports" : {
            "title_tag" : true,
            "html5" : [
		"comment-list",
		"comment-form",
		"search-form",
		"gallery",
		"caption"
            ],
            "automatic_feed_links" : true,
            "post_formats" : [
                "aside",
		"gallery",
		"link",
		"image",
		"quote",
		"status",
		"video",
		"audio",
		"chat"
            ],
            "post_thumbnails" : ["post", "page"],
		"custom_background" : {
			"default_color" : "#333",
			"default_image" : "",
			"default_repeat" : "",
			"default_position_x" : "",
			"default_attachment" : "",
			"wp_head_callback" : "my_callback",
			"admin_head_callback" : "my_admin_callback",
			"admin_preview_callback" : "my_preview_callback"
		},
		"custom_header" : {
			"default_image" : "",
			"width" : 0,
			"height" : 0,
			"flex_width" : false,
			"flex_height" : false,
			"uploads" : true,
			"random_default" : false,
			"header_text" : true,
			"default_text_color" : "#aaa",
			"wp_head_callback" : "my_callback",
			"admin_head_callback" : "my_admin_callback",
			"admin_preview_callback" : "my_preview_callback"
		}
        }
    }

NOTE: values that might have a dash in the standard PHP call have been changed to underscores. Ex. <?php add_theme_support('title-tag') ?> becomes 'title_tag' in config.json.