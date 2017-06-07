Parrot installs the xhprof PHP extension and goes halfway to setting up the web-based user interface, though not everything is linked up to work immediately. You will need to create two symlinks inside parrot:

* `/usr/share/php-xhprof/xhprof_lib` pointing to `/usr/share/php-xhprof/lib`
* `/usr/share/php/xhprof_html` pointing to `/usr/share/php-xhprof/html`

Which you can do by ssh'ing into the Parrot VM and running the following:

* `sudo ln -s /usr/share/php-xhprof/lib/ /usr/share/php-xhprof/xhprof_lib`
* `sudo ln -s /usr/share/php-xhprof/html/ /usr/share/php/xhprof_html`

Then you need to edit the virtual host definition for Xhprof so that the PHP is executed, adding these lines inside the `<Directory>` element in `/etc/apache2/conf-enabled/xhprof.conf` (inside parrot):

```
    <FilesMatch "\.php$">
      SetHandler  "proxy:fcgi://127.0.0.1:9999"
    </FilesMatch>
```

Then restart apache inside parrot (`sudo service apache2 restart`), and you can access the web-based interface by visiting:

    http://localhost:8181/xhprof

From the host.

Settings for Drupal
-------------------

If you use the Devel module you can enable xhprof logging by using the following for the settings on Devel's configuration page:

For the xhprof path: 

    /usr/share/php-xhprof

For the xhprof URL:

    http://localhost/xhprof