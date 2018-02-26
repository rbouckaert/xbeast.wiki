X-BEAST (cross-beast) is an attempt to make code between BEAST 1 & 2 work together. Both have a very similar code base, but many models available in one version are not available in the other, and vice versa. Though it typically is not too hard to port models from one version to the other, testing takes up a lot of time, and if both code bases could work together that would make for a more powerful BEAST!

## Phase 1: common file format

Make BEAST 1 & 2 objects serialiasable in/from the same format of XML and JSON. To this end, objects must be able to tell what the relevant 'input's are that needs serialising as well as being able to be constructed from a file.
In BEAST 2 there is the Input class, but in BEAST 1 this information is mostly stored in XML parsers, typically one for each object. X-BEAST can serialise any object that
* Has a constructor with <code>@Param</code> annotations or <code>@Description</code> annotation to identify it as something that can be serialised.
* Has getters and (potentially) setters for each entry annotated with a <code>@Param</code> annotations. 


This mostly affects BEAST 1 objects, but is quite straight-forward. BEAST 2 code is also affected in having to change some method names to prevent clashes with BEAST 1, as well as imports (see [converting BEAST 2 to X-BEAST](https://github.com/rbouckaert/xbeast/wiki/Converting-BEAST-2-to-X-BEAST))

Some issues I ran into with BEAST 1 objects that require a little bit extra work:
* Not every object remembers its c'tor arguments, e.g. Tree and its starting tree. For those, an extra member is required to track the c'tors arguments.
* Some objects generate derivative objects, e.g. parameters on a Tree used by operators. This breaks the serialisation model, but can easily be fixed by changing operators to apply to the tree, and internally transfer the parameters to the operator.

## Phase 2: common interfaces

Synchronise interfaces. This probably requires BEAST 1 & 2 coders to sit together for some time and decide how to ensure all functionality of both BEAST 1 & 2 can be captured by a common set of interfaces.

## Phase 3: common GUI

BEAUti needs to be reworked so that BEAST 1 & 2 models can be mixed and matched. BEAUti 2 is a GUI-generator experiment that mostly works, but can benefit from major refactoring/rewriting.