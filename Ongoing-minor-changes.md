2017.08.10

Added a modvar to switch dataobject caching on or off. The switch is a checkbox in the dynamicdata back end.
Required database change:

    INSERT INTO `xar_module_vars`( `module_id`, `name`, `value`) VALUES (9,'caching',0);