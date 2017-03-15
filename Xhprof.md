Parrot installs the xhprof PHP extension and sets up the web-based user interface. You can access it by visiting:

    http://localhost:8181/xhprof

From the host.

Settings for Drupal
-------------------

If you use the Devel module you can enable xhprof logging by using the following for the settings on Devel's configuration page:

For the xhprof path - though note that you currently need to manually set up a symlink inside parrot from `/usr/share/php-xhprof/xhprof_lib` to `/usr/share/php-xhprof/lib`: 

    /usr/share/php-xhprof

For the xhprof URL:

    http://localhost/xhprof