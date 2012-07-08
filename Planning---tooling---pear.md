# Planning - Tooling - Pear

Pear-Support is not present in PDT. However there should be a tool to access and manage pear installations. This may be more useful to create a project local pear installation. Why? If you have two projects that require different versions of the same pear module this is always a conflict.

PHP-Maven already contains code to manage local pear installations: [maven-php-pear](https://github.com/php-maven/maven-php-plugin/tree/master/branches/2.0-SNAPSHOT/maven-php-pear)
This may be used or adapted by a pdt pear tooling.