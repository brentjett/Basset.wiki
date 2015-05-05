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
            "post-formats" : [
                "status", 
                "quote", 
                "gallery", 
                "image", 
                "video", 
                "audio",
                "link", 
                "aside", 
                "chat"
            ]
        }
    }

NOTE: values that might have a dash in the standard PHP call have been changed to underscores. Ex. <?php add_theme_support('title-tag') ?> becomes 'title_tag' in config.json.