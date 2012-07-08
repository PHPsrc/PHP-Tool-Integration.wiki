# Planning - Core - Dynamic tooling framework support

A php project is made of several utilities, libraries and frameworks.
Similar to eclipse webtools there should be a support for registering/ activating and installing various tools.

Something like "this is a zend project" or "this project uses smarty templates". There are two phases needed. Similar to m2e or subversive there should be a registry and an installation dialog. Additional plugins can be downloaded once a project is created or checkout from version control systems. This would be rather smart because the users do not care about where to get the pdt community plugins.

The second phase should be to provide API and identfy how a community plugin can customize the project. For example smarty-pdt simply installs additional validators and registers with "tpl" file types. There may be additional tools that will be installed, for example code creation for "smarty template functions" etc.



***

An example implementation of this can be found in the Symfony plugin. It creates an [Extension point](https://github.com/pulse00/Symfony-2-Eclipse-Plugin/blob/master/com.dubture.symfony.ui/schema/projectWizardExtension.exsd) to which other plugins can register. The [extension point implementation](https://github.com/pulse00/Symfony-2-Eclipse-Plugin/blob/master/com.dubture.symfony.ui/src/com/dubture/symfony/ui/wizards/ISymfonyProjectWizardExtension.java) has 2 possiblities to interact with the project wizard:

1. Add elements to the UI
2. Alter the project configuration upon finishing the wizard.

