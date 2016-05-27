## Adding JavaScript/Scripts to WordPress Theme

Reference: [WordPress Codex](https://codex.wordpress.org/Function_Reference/wp_enqueue_script) 
[Using JavaScript Codex](https://codex.wordpress.org/Using_Javascript)
[Restrict JS files to single page](http://orbitingweb.com/blog/preventing-plugins-from-loading-js-css-on-all-pages/)

### Getting started using SFTP

First, add the `js` file to WordPress theme's `js directory` using SFTP.

### Add `wp_enqueue_script` to `functions.php` file in WordPress theme

Example for `skrollr.js` and `enquire.js`:

    function toolsetbootstrap_child_scripts() {
      wp_enqueue_script( 'skrollr js', get_stylesheet_directory_uri() . '/js/skrollr.min.js');
      wp_enqueue_script( 'enquire js', get_stylesheet_directory_uri() . '/js/enquire.min.js');
    }

    add_action( 'wp_enqueue_scripts', 'toolsetbootstrap_child_scripts' );

### Add `<script>` to `footer.php` file in WordPress theme

Example for `skrollr.js` and `enquire.js`:

    <script type="text/javascript" src="/js/skrollr.min.js"></script>
    <script type="text/javascript">
          var s = skrollr.init();
    </script>
    <script type="text/javascript" src="/js/enquire.min.js"></script>