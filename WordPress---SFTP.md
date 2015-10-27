## Adding files to WordPress using SFTP

[SFTP Reference](https://support.cs.utah.edu/index.php?option=com_content&task=view&id=33&Itemid=59)

### Login using SFTP - ARRA Example

To login using the command line, type `sftp -P 2222 arra@45.33.90.138`. Command will then prompt the user to enter a password for access.

Once logged in, `pwd` will show working directory. `ls` will show a list of directories and files in a directory.

### Selecting a directory

Use `cd` followed by the directory name to switch to a specific directory. Example: `cd wp-content`

### Adding a file to a directory

Use `pwd` to verify that you are in the correct directory for adding a file. Use `put` followed by the file path. Example: `put Desktop/skrollr.min.js`

After adding the new file, verify it is listed in the directory by using `ls`

### Removing a file from a directory

Use `pwd` to verify that you are in the correct directory for removing a file. Use `rm` followed by the file name. Example: `rm skrollr.min.js

### Ending SFTP access

Use `bye` to exit SFTP
