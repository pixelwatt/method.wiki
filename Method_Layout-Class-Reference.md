## Goal

The goal of this class if to consolidate frontend markup and related database queries, allowing content pulled from the database to be reused as much as possible.

## Methods

**Abstract Methods:**

- set_opts()
- determine_attributes()
- build_header()
- build_footer()
- build_components()

**Post Meta Methods:**

- get_meta()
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

- array_to_ul()
- array_to_p()
- format_tags()
- check_key()
- filter_content()
- str_replace_assoc()
- inject_modal()

**Other:**

- [build_page()](https://github.com/pixelwatt/method/wiki/Method:-build_page())
- [build_layout()](https://github.com/pixelwatt/method/wiki/Method:-build_layout())
