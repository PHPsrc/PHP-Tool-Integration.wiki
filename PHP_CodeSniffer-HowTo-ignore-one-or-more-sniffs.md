> [Wiki](Home) ▸ [[Tools]] ▸ [[PHP_CodeSniffer]] ▸ **HowTo ignore one or more sniffs** 

HowTo ignore one or more sniffs
===============================

If you want to ignore one or more sniffs and don’t want to create file
error markers follow these steps:

1\. To ignore a sniff you need that source id which is defined at
**source attribute** in the debug output.

![][0]

2\. From the menu bar select **Window** -&gt; **Preferences**

3\. From the tree view of Preferences page select **PHP Tools** -&gt;
**PHP CodeSniffer**.

4\. Enter the source id(s) in the **Ignore Sniffs** Field. Several sniffs
are separated by a comma.

![][1]

5\. If you are ask do **not** rebuild your project.

  [0]: images/php_codesniffer/phpcs-output.gif
  [1]: images/php_codesniffer/phpcs-config-ignore-sniffs.jpg