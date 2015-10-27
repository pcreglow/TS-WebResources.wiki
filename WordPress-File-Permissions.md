## Changing file permissions in WordPress - `chmod`

[`chmod` Reference](http://sp.uconn.edu/~msaba/sysadmin/user/FilePermissions.html)

### Determining the file permission of a file using SFTP

In SFTP, you can check the file permission of a file with the following command: `ls -l <file name>`

Example from ARRA website:

    ls -l footer.php
    -rw-r--r--    0 8373     33           1237 Oct 23 20:46 footer.php

### Changing the file permission of a file using SFTP and chmod

In SFTP, you can change the file permission of a file with the following command: `chmod <numeral> <file name>`

Example from ARRA website:

    ls -l functions.php
    -rw-r--r--    0 8373     33          56861 Oct 23 20:47 functions.php

    chmod 664 functions.php
    Changing mode on /wp-content/themes/toolset-bootstrap/functions.php

    ls -l functions.php
    -rw-rw-r--    0 8373     33          56861 Oct 23 20:47 functions.php