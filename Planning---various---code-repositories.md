# Planning - Various - Code repositories

There are currently three repositories we know of:
* Pear channels (see [[Planning - Tooling - Pear]] too)
* Composer/Packagist
* PHP-Maven
* Flow3/Typo3-Forge


Support for code repositories should be done to
* Browse code repositories for favorite products and libraries
* Distribute/Build a project and upload to a code repository
* Enable a library/ download and activate from code repositories


***

Assumptions:
1) Each module is identified by: A Vendor ID, A Module ID, A Version number
2) Some repositories may be searchable by human readable tags/ categories

A core module provides a central API to access repositories and find modules. Repositories can be created by extensions, programmatically (tmeporary repository) or by user frontend within the preferences. Sample to access the repository by module:

    final RepositoryProvider provider = RepositoryPlugin.getProvider();
    final FindResult result = provider.findModule("phpdoc.org", "phpdoc", "2.0.0-alpha3");
    if (result.isOk()) {
        for (final IModuleVersion module : result.moduleVersions()) {
            System.out.println(module.getUri());
            final InputStream is = module.startDownload();
        }
    }

Sample to access a temporary repository

    final RepositoryProvider provider = RepositoryPlugin.createProvider("PEAR", "http://pear.phpunit.de");
    if (provider.check()) {
        for (final IModule module : provider.listModules()) {
            for (final IModuleVersion version : module.listReleaseVersions()) {
                System.out.println("found module " + module + " with version " + version);
            }
            System.out.println("most recent versions of module " + module + " is " + module.getNewestReleaseVersion());
            for (final IModuleVersion version : module.listDevVersions()) {
                System.out.println("found module " + module + " with development version " + version);
            }
            System.out.println("most recent development versions of module " + module + " is " + module.getNewestDevVersion());
        }
    }

Sample to find by tags

    final RepositoryProvider provider ......
    if (provider instanceof ITagAwareProvider) {
        final ITagAwareProvider tagProvider = (ITagAwareProvider) provider;
        for (final String tag : tagProvider.getAvailableTags()) {
            System.out.println("Found repository tag: " + tag);
            for (final IModule module : tagProvider.listModulesByTag(tag)) {
                ....
            }
        }
    }

The method getProvider returns a provider that will include results from all other providers that are added through extensions and windows-preferences. Plugins are able to register new provider factories through extensions. Provider factories are identified thorugh an unique string (see above the string "PEAR"). As a parameter for creating the provider a simple string is given. The string is not validated by the core plugin. However most of the time it may be a simple uri but the plugin realizing the repository is able to put any other content into the string.


Through extensions the plugin registers

1. A new wizard

2. An edit wizard

3. A delete action (for additional processing if the repository is removed by the user)

4. UI actions for repositories, modules, versions (f.e. flushing local caches, manage remote repositories)
