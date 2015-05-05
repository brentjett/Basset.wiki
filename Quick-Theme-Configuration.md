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
        },
        "scripts" : {},
        "styles" : {
            "dashicons" : {},
            "main" : {
                "path" : "style.less"
                "dependancies" : ["dashicons"]
            }
        },
        "nav_menus" : {
            "header" : "Header Menu",
            "footer" : "Footer Menu"
        },
        "meta_tags" : {
            "chars" : {
                "charset" : "UTF-8"
            },
            "ie-compat" : {
                "content" : "IE=edge",
                "http-equiv" : "X-UA-Compatible"
            },
            "viewport" : "width=device-width, initial-scale=1.0",
            "referrer" : "always"
        }
    }

NOTE: values that might have a dash in the standard PHP call have been changed to underscores. Ex. <?php add_theme_support('title-tag') ?> becomes 'title_tag' in config.json.