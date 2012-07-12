Here's a list of things that came up during development of the symfony plugin. It might be useful to find a solution for these issues also for other frameworks:


h2. Exclude specific folders from search 

Some frameworks contain log or cache folders, which can contain huge files after some time of local development. When searching the project, eclipse also searches the these files, which is usually unnecessary and increases search time a lot.

