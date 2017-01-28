Language: [[en|en Hooks]], [[de|de Hooks]]

Hooks allow to the user to extend the functional extent of a WordPress-Plugins. The following Hooks are deposited in *Cachify* and can be addressed or controlled via code:

### cachify_skip_cache
Extension of the Exception List.

Code examples:
```
// Cache exception for the category Example
add_filter(
    'cachify_skip_cache',
    function() {
    	return (
    	    in_category('example') ? true : false
    	);
    }
);
```

```
// Cache exception for the home page
add_filter(
    'cachify_skip_cache',
    function() {
    	return is_home();
    }
);
```

*Type: Boolean*

### cachify_minify_ignore_tags
Controls the minimization of browser output.

*Type: Array*

***

# Jumping marks
* [[Cache Methods|en Cache Methods]]
* [[Functionality|en Functionality]]
* [[Settings|en Settings]]
* [[Hooks|en Hooks]]
* [[FAQ|en FAQ]]
* [[Features|en Features]]
* [[Download|en Download]]
* [[Donate|en Donate]]
* [[Changelog|en Changelog]]