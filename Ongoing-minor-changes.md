2017.08.09

First push of autoload function to the core. Autoload (for now) is enabled if variable caching (in the var/cache/config.caching.php file) and dynamicdata caching (in the Dynamicdata backend) is enabled.

2017.08.10

Added a modvar to switch dataobject caching on or off. The switch is a checkbox in the Dynamicdata back end.
Required database change:

    INSERT INTO `xar_module_vars`( `module_id`, `name`, `value`) VALUES (9,'caching',0);

2017.08.10

There is now support for flushing the cache_data table (used in dynamicdata caching) in the Themes backend along with the other cache controls.

2017.08.17

The default behavior of Xaraya's mail module concerning images in emails is to embed them. There is now support in the mail module backend for turning this off, in which case the image source needs to be a valid URL.
