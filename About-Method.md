## About Method

Method is a base theme designed to facilitate custom theme-building at an accellerated pace, without sacrificing code efficiency or site performance. The theme uses Twitter's Bootstrap 5 framework as the foundation for building the frontend, while using the CMB2 framework on the backend to provide a workflow for programatically creating and configuring metaboxes for custom post editor options and the theme options page. CMB2 offers a wide variety of field types to choose from when building metaboxes, and allows you to create custom field types if needed.

This theme was designed for building fully-customized solutions and is not intended to be a turn-key solution. Especially in reguards to the frontend, Method essentially provides you with a blank slate to efficiently build from.

This theme is maintained by Rob Clark, and is frequently updated thanks to the awesomeness of [The Bold Agency](https://theboldagency.co), who allows Rob to merge in new enhancements and improvements developed during agency projects. Without Bold, this would be a pretty stagnant project.

## Basic Concepts

#### All Frontend Code is Consolidated for Maxiumum Performance

All frontend markup for the theme should be contained within the theme's layout class (inc/class-theme-layout.php) and not within the template files themselves. Instead, template files should simply create create a new layout object and call the build_page() method, passing the method arguments to either identify as a single post or archive. 

For example, single.php would look like this:

```php
<?php
	get_header();
	$layout = new MethodThemeLayout;
	echo $layout->build_page( $post->ID );
	get_footer();

```

While archive templates would look like this:

```php
<?php
	get_header();
	$layout = new MethodThemeLayout;
	echo $layout->build_page( '', true );
	get_footer();

```

Markup for generating the frontend should be contained within the theme layout class, inside the build_header(), build_footer(), and build_components() methods, plus any additional methods that you create.

**By consolidating code into a single class, post meta and theme options can be queried once, and then reused as needed by different layout components without the need for additional database queries.**

The Method_Layout class, which the theme layout class extends, contains serveral helpful methods for efficiently interacting with meta and theme option arrays stored within the class, allowing you to write efficient code and never having to directly access the associated class properties. A full list of Method_Layout's properties and methods can be found [here](https://github.com/pixelwatt/method/wiki/Method_Layout-Class-Reference).

#### Custom Metaboxes and Theme Options Are Programmatically Set Using CMB2

#### Theme CSS is Contained Within theme.scss



