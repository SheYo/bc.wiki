# BethelKS Custom Theme Information

The theme for Bethel College is completely custom, it has no parent themes that it relies on.

### Theme Structure

The theme folder is located at public_html/themes/custom/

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

### Twig Templating Language

For the official twig documentation, please visit: https://twig.symfony.com/

Twig is a templating language that compiles down to PHP code. It is used by Drupal to build dynamic, custom pages. The way that twig works with Drupal is by defining a cascading series of files that start general in terms of structure and become more and more specific.

For example, when templating the way a basic page is going to look like in Drupal, you start with a file named something along the lines of **html.html.twig**. Within this file you define where the various regions that are defined in your **bethelks.info.yml** file are placed and in what way they're placed.

From there you define separate files for each of your regions, which may have names like **region--footer.html.twig**. In these files you can structure the where the content is going to be placed. The content is piped in automatically by Drupal through the use of a variable called _content_. The contents of the _content_ variable can be defined in the backend of Drupal by moving, deleting, editing, and creation of blocks. All of those actions can be done by going to Structure > Block layout.