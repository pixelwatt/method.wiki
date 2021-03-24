---
PageTitle: Functions.php Structure
MetaDescription: Here, you'll find a rundown of how the includes for functions.php are seperated out.
---

To prevent the `functions.php` file from becoming an untennable nightmare, its contents have been split into 10 different files, all of which are located under the /lib folder. Each of these files and the content within them is expanded on below:

----

### lib/admin-customization.php

This file contains functions for customizing and optimizing the WordPress dashboard.

These customizations and optimizations include:
* Enqueueing the WordPress-bundled _jquery-ui-modal_ assets (styles and js), and a custom admin stylesheet (located at `assets/css/admin-styles.css`)
* Hooking onto the _admin\_footer_ action to add javascript and HTML markup for a reference dialogue for [Format Tags](https://github.com/pixelwatt/method/wiki/Format-Tags). (Work on a cleaner implementation for adding custom dialogues which are only added as needed is in progress)
* Overrides for Ninja Forms and Yoast SEO to clean up the editor (see [Plugin Overrides](https://github.com/pixelwatt/method/wiki/Plugin-Overrides))
* If the theme was built to include support for custom login screen styles, functions setting up the custom styles and behavior for the login screen are found in this file.

----

### lib/class-method-layout.php

This file contains the Method_Layout class, an abstract class that the theme extends and uses to build out the frontend of the site. This class contains server methods to aid in efficiently building frontend markup and interacting with data. A full reference for Method_Layout can be found [here](https://github.com/pixelwatt/method/wiki/Helper-Functions). In most cases, this file should not be edited.

----

### lib/class-theme-layout.php

This file contains the theme's layout class, which extends the Method_Layout class. Here, you'll find the set_opts(), determine_components(), build_header(), build_footer(), and build_components() methods, which you'll use to build out your site's frontend.

----

### lib/cmb2-helper-functions.php

This file contains functions to aid in creating CMB2 metaboxes.

----

### lib/cmb2-metaboxes.php

The file contains all CMB2 metabox registrations, and the sets of options each metabox should include.

----

### lib/cmb2-options-loader.php



----

### lib/helper-functions.php 

Here you'll find many helpful functions to aid in content and metabox building. See [Helper Functions](https://github.com/pixelwatt/method/wiki/Helper-Functions) for more a detailed reference of these functions.

---

### lib/post-types-and-taxonomies.php

---

### lib/theme-customization.php

---

### lib/theme-setup.php

