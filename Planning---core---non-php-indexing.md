DLTK/H2 Indexing framework currently allows indexing only for sourcemodules, hence framework configuration files can't be indexed using this existing architecture.

There's a first approach on a separate indexing framework available here: https://github.com/pulse00/eclipse-indexing-framework.

The plugin uses [Apache Lucene](http://lucene.apache.org/core/) to index various filetypes. 

An example implementation can be found in the [Composer Plugin](https://github.com/pulse00/Composer-Eclipse-Plugin).