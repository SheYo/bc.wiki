# BethelKS Custom Theme Information

The theme for Bethel College is completely custom, it has no parent themes that it relies on. For a complete guide on Drupal 8 themeing please visit https://www.drupal.org/docs/8/theming

### Theme Structure

The theme folder is located at public_html/themes/custom/. For a complete guide on the folder structure of any typical Drupal 8 theme please visit https://www.drupal.org/docs/8/theming-drupal-8/drupal-8-theme-folder-structure

- bethelks
    - bootstrap
        - css
            - CSS files used by Bootstrap
        - js
            - JS files used by Bootstrap
    - config
        - install
            - bethelks.settings.yml
    - css
        - global.css
        - select-arrow.jpg
    - font-awesome
        - css
            - CSS files used by Font Awesome
        - fonts
            - Font files used by Font Awesome
        - less
            - CSS files using the LESS preprocessor used by Font Awesome
        - scss
            - CSS files using the SCSS preprocessor used by Font Awesome
    - js
        - global.js
        - home_page.js
        - isotope.min.js
        - parallax
            - Various files used by the Parallax JS library
    - owlCarousel
        - assets
            - Various CSS and Image Files used by Owl Carousel
        - Various files used by Owl Carousel
    - templates
        - Various files and folders used by the Twig templating language to build pages
    - Various configuration and assets used by the theme

### Theme .YML (YAML) Files

For the official YAML documentation, please visit: http://www.yaml.org/spec/1.2/spec.html
For the official 

YAML is a sort-of configuration language that can be used for anything. With the advent of Drupal 8, they brought YAML files with them. Important files that use YAML are the following: **bethelks.info.yml**, **bethelks.libraries.yml**, and **bethelks.breakpoints.yml**.

**bethelks.info.yml** is where the main configuration for the theme is located. Here you can find the predefined regions that each page is to use, as well as the name, description, libraries, and the required core version. For more information on the .info.yml file of themes please visit https://www.drupal.org/docs/8/theming-drupal-8/defining-a-theme-with-an-infoyml-file

**bethelks.libraries.yml** is where all of the JS/CSS libraries, custom or not, are defined to be able to be used within the theme. This file is used in conjunction with the 'libraries' section of the **bethelks.info.yml** file. For more information on the structure of this file please visit https://www.drupal.org/docs/8/creating-custom-modules/adding-stylesheets-css-and-javascript-js-to-a-drupal-8-module

**bethelks.breakpoints.yml** is the least important of the three of these files, however still very important. Any module that uses content that may need to be responsive looks for this file in the current theme that is running and uses these breakpoints to be responsive. For more information on the structure of this file please visit https://www.drupal.org/docs/8/theming-drupal-8/working-with-breakpoints-in-drupal-8

Themes aren't the only thing that use YAML files, custom built modules require usage of YML files, and sometimes community modules require YAML files to define various content.

### Twig Templating

For the official twig documentation, please visit: https://twig.symfony.com/

Twig is a templating language that compiles down to PHP code. It is used by Drupal to build dynamic, custom pages. The way that twig works with Drupal is by defining a cascading series of files that start general in terms of structure and become more and more specific.

For example, when templating the way a basic page is going to look like in Drupal, you start with a file named something along the lines of **html.html.twig**. Within this file you define where the various regions that are defined in your **bethelks.info.yml** file are placed and in what way they're placed.

From there you define separate files for each of your regions, which may have names like **region--footer.html.twig**. In these files you can structure the where the content is going to be placed. The content is piped in automatically by Drupal through the use of a variable called _content_. The contents of the _content_ variable can be defined in the backend of Drupal by moving, deleting, editing, and creation of blocks. All of those actions can be done by going to Structure > Block layout.

A useful tool, moreover, it is completely necessary, to use whilst editing the look and feel of the theme is to enable twig debugging. For a detailed guide on that, please visit https://www.drupal.org/docs/8/theming/twig/debugging-twig-templates