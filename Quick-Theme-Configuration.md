Basset child themes can create a file called config.json in their root which basset will look for and read if found. Here's an example of a config.json file.

    {
        "theme_supports" : {
            "title_tag" : true
        }
    }

NOTE: values that might have a dash in the standard PHP call have been changed to underscores. Ex. <?php add_theme_support('title-tag') ?> becomes 'title_tag' in config.json.