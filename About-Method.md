## About Method

Method is a theme designed to facilitate custom theme-building at an accellerated pace while maintaining efficiency and performance, using Bootstrap 5 and CMB2.

When building with this theme, all frontend markup is contained within a layout class, which extends Method's abstract layout class ([Method_Layout](https://github.com/pixelwatt/method/wiki/Method_Layout-Class-Reference), found inside lib/class-method-layout.php). When a page is built using this class, all of the queried post's meta and the site's theme options are stored within properties of the layout class and accessed/reused as needed. By consolidating all frontend code into once place and reusing these arrays of options and post meta, database queries are kept at an absolute mimumum, thus keeping load times for Method-based themes incredibly low, especially when hosted on servers that support object and full-page caching.

To aid in building frontend components, the parent class contains many helpful methods for using post meta and theme options data. Full documentation for Method_Layout can be found on [the wiki](https://github.com/pixelwatt/method/wiki/Method_Layout-Class-Reference).

## Installation

First and foremost, it is recommended that you use the [Method Generator](https://github.com/pixelwatt/method-generator) project to create a custom build of the Method theme that is optimized for your specific needs. This tool will create a theme build with correct prefixes, namespaces, and theme information.

Once you have created a custom build of the theme, or are content with using the Method theme as-is, follow the instructions below to get your copy of the theme ready for local development.

### Prerequisites

Method includes many helpful gulp tasks to help automate development. To use these tasks, you'll need:
- [Node / NPM](https://nodejs.org/en/)
- [Gulp (v4.0.0+)](https://gulpjs.com/)
- [Dart SDK (For Dart SASS)](https://dart.dev/get-dart#automated-installation-and-updates)

### Installing Dependencies:

1. Navigate to the theme folder in your terminal/command prompt/PowerShell and run the following command to install all of the project’s prerequisites into `./node_modules`:
`npm install --save-dev`
2. Once the installation finishes, run the following command to compile your theme's stylesheets and javascript:  `gulp scripts styles`  
This will generate the theme's theme.css, theme.min.css and scripts.js files.