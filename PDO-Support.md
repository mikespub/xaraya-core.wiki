Xaraya uses the Creole DB abstraction middleware. Some years ago that project ended, and its web site has since been removed. The code is still available on Sourceforge.

Nonetheless Creole has been a useful tool over time and generally gives no trouble. That said, at some point or other Xaraya needs to move on also. We have therefor recently added PDO support, and some time in the (far?) future Creole will be deprecated and eventually removed.

For new installs PDO can be enabled by changing the following line in var/config.system.php

    $systemConfiguration['DB.Middleware'] = 'Creole';

to 

    $systemConfiguration['DB.Middleware'] = 'PDO';

