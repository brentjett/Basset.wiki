The Basset theme includes a less compiler for on-the-fly compiling. LESS stylesheets can be enqueued using the standard wp_enqueue_style() function or in the "enqueue_styles" section of a `config.json` file.

## Including Stylesheets
Including a less stylesheet from a child theme using wp_enqueue_style()
```php
add_action('wp_enqueue_scripts', function() {
    wp_enqueue_style('my-child-theme', get_stylesheet_directory_uri() . '/style.less');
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

## Add Variables to the compiler
You can declare variables in PHP that will be available to a stylesheet at compile time.
```php
add_filter('less_vars', function($vars, $handle) {
    $vars['main_color'] = '#000000';
    return $vars;
}, 10, 2);
```

These variables will be available to any stylesheet that gets compiled. Note: Variables that are declared within the stylesheet will override any with the same name returned from the less_vars filter.

```less
body {
   color: @main_color; // outputs #000000
}

h1 {
    @main_color: red;
    color:@main_color; // outputs red
}
```

Variables can also be scoped inside a particular stylesheet with the handle argument. The handle corresponds to the name with which that stylesheet was registered or enqueued.

```php
add_filter('less_vars', function($vars, $handle) {
    if ($handle == 'my-child-theme') {
        $vars['main_color'] = '#000000'; // This var will only be declared inside my main stylesheet
    }
    return $vars;
}, 10, 2);
```

## Register custom functions to the compiler
Add wp-less reference here.

See full less language documentation at [Lesscss.org](http://lesscss.org/features). See compiler documentation at [Leafo](http://leafo.net/lessphp/docs/). The compiler was adapted to WordPress with the [wp-less project](https://github.com/sanchothefat/wp-less).