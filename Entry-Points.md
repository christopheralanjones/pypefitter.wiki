Pypefitter endeavors to be pluggable and as such it depends heavily on entry points. A set of top-level entry-points is provided by Pypefitter itself, but these can then be augmented by additional entry points contributed by other Pypefitter plugins.

Entry Point | Description
----------- | -----------
pypefitter.providers | Allows providers to be registered with Pypefitter.
pypefitter.providers.actions | All actions that must be supported by all Providers.

In addition to these global entry points, it is possible to define similar entry points on a per-provider basis. This is done by binding entries to the provider-specific namespaces. For example, for a provider with a plugin ID of 'jenkins', then the provider can declare its own actions using the 'pypefitter.providers.jenkins.actions' entry point. The table below describes some of the most common provider-specific entry points.

Entry Point | Description
----------- | -----------
pypefitter.providers.\<provider\>.actions  | Actions specific to the \<provider\>.
pypefitter.providers.\<provider\>.emitters | The emitters that are supported by the \<provider\>.


