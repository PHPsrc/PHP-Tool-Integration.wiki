## Current status

DLTK/H2 Indexing framework currently allows indexing only for sourcemodules, hence framework configuration files can't be indexed using this existing architecture.

There's a first approach on a separate indexing framework available here: https://github.com/pulse00/eclipse-indexing-framework.

The plugin uses [Apache Lucene](http://lucene.apache.org/core/) to index various filetypes. 

An example implementation can be found in the [Composer Plugin](https://github.com/pulse00/Composer-Eclipse-Plugin).

## Registration

An open question is how to register the builder of the indexer to the configuration for new projects. The end user should not manually have to choose to add the indexing-builder during project creation, so the indexer needs to figure out somehow during project creation that it needs to add it's builder to the project configuration.

The current implementation looks like this:

1. During startup of eclipse the indexing framework gets all registered [build-participants](https://github.com/pulse00/eclipse-indexing-framework/blob/master/com.dubture.indexing.core/src/com/dubture/indexing/core/IndexingCorePlugin.java#L110)
2. It then checks all projects in the workspace for the corresponding nature of the participant.
3. If the project has the required nature, the indexer adds the builder to the configuration.

This method is suboptimal, as the builder gets added only during project startup. So for newly created projects, there's no indexer available until the next startup.
 