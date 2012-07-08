* Planning - Various - Extended debugging

Some frameworks do rewrite the classes. Flow3 and Doctrine create proxy classes. PHP-Maven rewrites the sources from src folder into target folder.

That means: To do successful debugging a plugin must be able to tell the debugger the correct line numbers and source files before applying breakpoints. There will be the option to map line numbers and files. This may also used by PHPUnit tooling to show up errors and code coverage too.