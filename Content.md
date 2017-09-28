This page will go over how to create four different types of content: pages, articles, staff, and facilities.

# Pages

Pages are created using the paragraphs module. The paragraphs module, in conjunction with the bootstrap paragraphs and classy paragraphs modules, allows you to create dynamic and custom pages. The paragraphs module allows you to create custom blocks that are not only editable in the backend of Drupal, but also editable by twig. When creating new paragraph blocks it is necessary that you enable twig debugging and understand templating. For more information on that you can visit the [Theme page](https://github.com/SheYo/bc/wiki/Theme) of this wiki.

The bootstrap paragraphs module adds premade paragraphs blocks that use bootstrap, and therefore are responsive. They are very useful things like columns and carousels. The classy paragraphs module allows you to attach classes to any of the paragraphs blocks.

To implement paragraphs on a new page you first start by going to the content tab and clicking 'Add content' and then clicking 'Basic page'. On the screen that comes up next, near the bottom of the WYSIWYG editor, there should be a button to add paragraphs. Once you're done, give the page a title and publish it.

# Articles

Articles only allow for three different things, a title, a body, and a featured image. The featured image is the only field out of the three that is optional. Having a title and a body is required. The featured image is recommended, but not required, to have an aspect ratio of 9x10. It is _**highly recommended**_, however, that the minimum width of the image is 360px and the minimum height is 400px.

To create an article you first go to the content page of the backend and click 'Add content' and then 'Article'.

Articles are rendered on the basic page template and nothing further than defining an article with those three attributes is needed to publish an article.

# Staff

Staff are generated using the custom BethelKS Staff module. To view current staff and edit/delete them you visit the content tab of Drupal's backend and click the 'BethelKS Staff' tab. To add a staff member you visit the same page and just click the button that says 'Add Staff'. Staff are automatically added to the on-site directory once they're added in the backend.

# Facilities

Facilities are managed the same way that staff are managed. The only difference is that they are located in the 'BethelKS Facilities' tab on the Content page within the backend of drupal.