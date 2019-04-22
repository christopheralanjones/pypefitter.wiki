Pypefitter uses a custom domain-specific language to define its pypelines. As with all languages this one requires some description of its properties, syntax, and semantics.

# Pypeline Definitions
Each abstract description of pipeline in Pypefitter is called a "definition" or a "pypeline definition" and is captured in a regular text file. By convention we've been using the `.pf` extension, but Pypefitter doesn't care. The pypeline definition file can be created using any text editor and should be source code controlled right alongside the code whose pipeline is being modeled.

Each pypeline definition has the following basic structure:
```
pypeline <pypeline-id> { ... }
```
The `pipeline-id' is a means of uniquely identifying this pypeline and its generated files. This is especially important when it comes to gathering and publishing metrics

The simplest possible pypeline definition is shown below:
```
pypeline my_pipeline { }
```
This is a simple pypeline that's enough to generate bare-bones output, but which doesn't really provide any useful capabilities.