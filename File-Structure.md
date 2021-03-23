#+title:  Method's File Structure

Below is a rundown of how the Method theme is organized and structured...

- **assets/**  
  Theme images and compiled javascript assets are stored here. Web-ready font files would also be stored under this directory.
  - **images/**  
    Images for your theme are stored in this directoy.
  - **js/**  
    Your theme's compiled javascript file and any additional scripts you need to add should be stored here.
- **inc/**  
  Libraries used by Method are stored in subfolders under this directory.
  - **bootstrap/**
  - **bootstrap-icons/**
  - **jarallax/**
  - **matchHeight/**
  - **tgm-plugin-activation/**
  - **wp-bootstrap-navwalker/**
- **lib/**  
  The functions.php file for this theme is split out into multiple files stored in this directory.
  - **admin-customization.php**
