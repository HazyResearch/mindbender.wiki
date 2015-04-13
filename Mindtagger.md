Mindtagger is an interactive data annotation tool primarily for developing knowledge base construction systems.

It is part of the Mindbender tool chain, which can be downloaded from the [releases page](https://github.com/HazyResearch/mindbender/releases).  How you prepare its input and use its output are documented in [a tutorial written for DeepDive](http://deepdive.stanford.edu/doc/basics/labeling.html) that discusses labeling data products.

The following sections (will) serve as a reference manual for Mindtagger configuration and templates.

## Using Mindtagger
### Launching Mindtagger
### Choosing a task
### Adding tags to data items
### Exporting tags
### Keyboard shortcuts


## Creating a new task
### mindtagger.conf
#### Specifying input

## Defining tag schema

Tag schema dictates what types of annotations Mindtagger should accept per input items.
There are several types of tags Mindtagger supports:

* *Simple tags* that do not have associated values and can be annotated to an item at most once.
* *Parametric tags* that have associated values.
  * by Arity
    * *Unary parametric tags* have a single value associated to them.  
    * *n-ary parametric tags* have n parameter values associated to them.  The values are identified by a parameter name, or an index number from 0 to n-1 if unnamed.
  * by Multiplicity
    * *Singleton parametric tags* can be annotated to an item at most once.
    * *Multiple parametric tags* can be annotated to an item more than once with distinct parameter values.

Tag schema defined for a task is a JSON object whose keys are the tag names and values describe the type of the tag.  Each value object describing the tag type can have the following keys defined:

* `type`: either `simple` (default) or `parametric`.
* `params`: one of the following where valid parameter type names are `string`, `boolean`, `int`, `float`, `number`, `object`.  Ignored when `type` is `simple`.
  * a parameter type name implying a unary tag
  * a positive number for the arity
  * an object whose keys are the parameter names and each value is the name of the parameter type.
* `values`: optionally, permitted values for a unary tag can be enumerated as an array.  

Here's an example schema for precision mode tasks, which defines a singleton unary tag `is_correct`, a multiple unary tag `comment`, and simple tags `input error` and `duplicate`:

```json
{
  "is_correct": {
    "type": "parametric",
    "params": 1,
    "values": [true, false, "?"]
  },
  "comment": {
    "type": "parametric",
    "params": "string",
    "multiple": true
  },
  "input error": { "type": "simple" },
  "duplicate": {}
}
```
Here's another example schema for recall mode tasks over text, which defines multiple unary tags `gene`, `phenotype` that take the mention positions (described as an opaque `object`) in the appearing sentence as their only parameter, and a multiple binary tag `expresses` that takes the two mention positions as its two parameters:
```json
{
  "gene": {
    "type": "parametric",
    "params": "object",
    "multiple": true
  },
  "phenotype": {
    "type": "parametric",
    "params": "object",
    "multiple": true
  },
  "expresses": {
    "type": "parametric",
    "params": {
      "gene": "object",
      "phenotype": "object"
    },
    "multiple": true
  }
}
```

The tag schema for a task can be provided in several ways:
* In a `schema.json` file next to the `mindtagger.conf` for the task.
* Using `MindtaggerTask.defineTags(Object)` in the task template.

Mindtagger uses distinct UI elements and data representations for different types of tags:

* Simple tags are annotated with a push-toggle button displayed per item, and each item will either have the tag defined or not in its tag storage.
* Parametric tags receive their parameter values through various user interactions, e.g., by selecting a span of text.  Multiple buttons and UI elements are displayed for composing the parameter values and adding/removing tags to an item.
  * Singleton parametric tags are represented directly, whereas multiple parametric tags are represented as an array under the name of the tag.
  * Unary tags are represented directly as their only parameter value unless they are named.
  * n-ary tags or named unary tags are represented as an object mapping the parameter names to their values.


## Creating/extending task template

### Rendering word arrays
#### Highlighting words
#### Making words selectable

### AngularJS syntax