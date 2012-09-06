# Planning - Tooling - Webserver

Apache and other webservwers should be integrated more deeper. So that users are no more depending on external configured web servers.

see [Webtools with tomcat and webproject](http://www.eclipse.org/webtools/community/tutorials/BuildJ2EEWebApp/BuildJ2EEWebApp.html) for details and options that webtools are introducing for j2ee.


patch for pdt provided: https://bugs.eclipse.org/bugs/show_bug.cgi?id=388972

General server support:

1. lhttp: Reuse a local apache installation (instrument existing executables)
2. whttp: Download and install apache and php from their corresponding homepages
3. xampp: Download and install a specific xampp version
4. remote: Connect to a "remote" server (maybe localhost): Publish files to a configured web root, prepare debugger path mappings etc.

PHP Maven:

5. phpmaven-nar: Download and install apache and php through phpnar
6. jetty: Use a jetty webserver with maven
7. tomcat: Use a tomcat webserver with maven

Project types to be supported:

1. (coming from webtools): Static web project
2. (self provided): pdt web projects
