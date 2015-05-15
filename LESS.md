The Basset theme includes a less compiler for on-the-fly compiling. LESS stylesheets can be enqueued using the standard wp_enqueue_style() function or in the "enqueue_styles" section of a `config.json` file.

Including a less stylesheet from a child theme using wp_enqueue_style()

```php
    add_action('wp_enqueue_scripts', function() {
        wp_enqueue_style('child-theme', get_stylesheet_directory_uri() . '/style.less');
    });
```

Including a stylesheet using config.json

```json
"enqueue_styles" : {
    "my-child-theme" : {
        "path" : "style.less",
        "dependancies" : ["open-sans"]
    }
}
```