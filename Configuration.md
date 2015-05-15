## Configuration
The basset theme offers the option to use JSON to configure your WordPress child theme rather than putting logical code into your functions.php file. By default, Basset looks for a file in the root of your child theme called config.json. The format of that file looks like this:

```json
{
    "theme_support" : {
        "title_tag" : true,
        "html5" : [
			"comment-list",
			"comment-form",
			"search-form",
			"gallery",
			"caption"
		]
    },
    "register_styles" : {
		"arvo-font" : {
			"path" : "http://fonts.googleapis.com/css?family=Arvo"
		}
	},
	"enqueue_styles" : {
		"child-theme" : {
			"path" : "style.less",
			"dependancies" : ["open-sans", "arvo-font", "dashicons"]
		}
	},
    "enqueue_scripts" : {
		"theme" : {
			"path" : "libraries/theme.js",
			"dependancies" : ["jquery"]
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
```
NOTE: values that might have a dash in the standard PHP call have been changed to underscores. Ex. <?php add_theme_support('title-tag') ?> becomes 'title_tag' in config.json.