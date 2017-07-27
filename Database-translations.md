We are currently working on enabling translations for content from the database.

For installs after August 1, 2017 this feature is already included in the core.

For older installs updating to the latest code 

    ALTER TABLE `xar_dynamic_properties` ADD `translatable` TINYINT UNSIGNED NOT NULL DEFAULT '0' AFTER `source` 
