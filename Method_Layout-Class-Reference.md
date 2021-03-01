The Method_Layout class is a PHP class for building the front-end of your site in an efficient and performance-friendly way. Method_Layout is an abstract class, meaning it cannot be used directly and must instead be extended by a theme-specific layout class.

## Goal

The goal of this class if to consolidate frontend markup and related database queries, allowing content pulled from the database to be reused as much as possible.

## Methods

**Abstract Methods:**

- [set_opts()](https://github.com/pixelwatt/method/wiki/Method-Reference:-set_opts())
- [determine_attributes()](https://github.com/pixelwatt/method/wiki/Method-Reference:-determine_attributes())
- [build_header()](https://github.com/pixelwatt/method/wiki/Method-Reference:-build_header())
- [build_footer()](https://github.com/pixelwatt/method/wiki/Method-Reference:-build_header())
- [build_components()](https://github.com/pixelwatt/method/wiki/Method-Reference:-build_components())

**Post Meta Methods:**

- [get_meta()](https://github.com/pixelwatt/method/wiki/Method-Reference:-get_meta())
- get_serialized_meta()
- get_headline()
- load_meta()
- unload_meta()
- get_loaded_meta()
- get_serialized_loaded_meta()
- get_loaded_headline()

**Theme Option Methods:**

- get_option()

**Utility Methods:**

- [array_to_ul()](https://github.com/pixelwatt/method/wiki/Method-Reference:-array_to_ul())
- [array_to_p()](https://github.com/pixelwatt/method/wiki/Method-Reference:-array_to_p())
- format_tags()
- check_key()
- filter_content()
- str_replace_assoc()
- inject_modal()

**Other:**

- [build_page()](https://github.com/pixelwatt/method/wiki/Method-Reference:-build_page())
- [build_layout()](https://github.com/pixelwatt/method/wiki/Method-Reference:-build_layout())
