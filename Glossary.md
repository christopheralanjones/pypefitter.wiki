Pypefitter has its own terminology although we've tried not to get too esoteric. This page will help you understand exactly what we mean when we say we mean something.

***

**Channel**. An integration point concerned with communication. Channels include things like email and text messaging. Channels can be provided by additional plugins via the required Python entry points.

**Definition**. A pipeline written in Pypefitter's pipeline definition language.

**Metric**. A description of some aspect of the generated pipeline that we want to observe and report on.

**Provider**. A high-level plugin that consumes the abstract Pypefitter definitions and which provides a pluggable set of emitters that produce executable pipeline code that can be consumed by the provider.

**Pypefitter**. A pluggable Python module that is used to generate executable software delivery pipelines for one or more target pipeline providers.

**Pypeline**. Software delivery "pipeline" just isn't very Pythonic so this is that with a "y" for an "i". This term actually describes the abstract Pypefitter pipeline definition whereas "pipeline" is used to describe the concrete, executable output that is generated for a specific provider..

**Stage**. A part of the overall pypeline that performs some work. Stages are actually the building blocks of all pypelines since they can be used to recursively define everything from the pypeline as a whole to the individual steps performed during pipeline execution.

**Valve**. As with real pipelines, valves in Pypefitter are used to restrict the flow in and out of stages. Valves can be thought of as conditions that must be satisfied before the next stage in the pipeline can be executed.
