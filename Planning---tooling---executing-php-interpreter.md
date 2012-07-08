# Planning - Tooling - Executing php interpreter

There are three ways to execute Toolings:

1. (classical projects) The php executable including debugging is set in php preferences (thats the way pdt already supports) and it is used in project. If there is no special configuration the default one is used.

2. (more extended usage) A framework or the project preferences manipulate the settings, for example it declares an required extension, setups it's own classpath. The default executable is used but is manipulated.

3. A framework or plugin will setup his own way to execute scripts.
