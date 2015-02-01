## Introduction

This document provides a detailed description of the key [data structures](#data-structures) and [mechanisms](#mechanics) employed by ComposerJs, and the [performance implications](#performance-implications) of those design decisions.


## Data Structures

### Handler Functions

Handler functions look like this:

```js
function summationHandler(input, output, current, modified) {
  // ...
}
```

where `output`, `current` and `modified` contain properties that the handler is solely responsible for creating (except where multiplexing is used), and where `input` contains properties derived by other handlers or provided via `set()`.

### Handler Specifiers

At the point a handler is registered on a node, a _handler-specifier_ is created that includes two lists of _relative-property-specifiers_ describing the inputs and outputs for the handler and how they will be mapped to the node they are being registered on, and a node-type if the handler is a specialized handler:

```
handler-specifier {
  handler: handler;
  nodeType: string;
  inputs: [relative-property-specifier];
  outputs: [relative-property-specifier];
}
```

### Relative Property Specifiers

So that handler properties can be mapped to arbitrary nodes (necessary since other nodes may define themselves as being the same as some previously defined node using `defineAs()`), _relative-property-specifiers_ are used for all mapping.

They have the following data structure:

```
relative-property-specifier {
  path: [string];
  name: string;
  as: string;
  list: boolean;
}
```

### Nodes

Each node, whether it be the root node, an optional node or a node-list, contains a number of handlers and a set of properties. To avoid having to copy data into and out of every pending handler, the `output`, `current` and `modified` maps associated with each handler act as the primary storage for the node. This requires that each property is doubly de-referenced each time `get()` or `set()` are invoked; once to find the map for a particular handler, and once more to find the property itself.

Since the model's name for the property may be different to the handler's name, the handler's name must be determined before the property can be retrieved. Since specialized handlers will only run if node is of the correct type, this type must be available. Finally, the list of multiplexed is also defined by the node.

Nodes, therefore, have the following data structure:

```
node {
  nodeType: string;
  handlerSpecifiers: [handler-specifier];
  handlerPropNames: {prop-name:string -> handler-prop-name:string};
  multiplexedProperty: {prop-name:string -> boolean};
  current: {handler-prop-name:string -> {handler-prop-name:string -> variant}};
  modified: {handler-prop-name:string -> {handler-prop-name:string -> variant}};
}
```

allowing `get()` to be implemented like this:

```js
Node.prototype.get = function(prop) {
  var handlerPropName = this.handlerPropNames[prop];
  return this.current[handlerPropName][handlerPropName];
}
```

and `set()` to be implemented like this:

```js
Node.prototype.set = function(prop, value) {
  var handlerPropName = this.handlerPropNames[prop];
  this.modified[handlerPropName][handlerPropName] = value;
}
```

Notice here how we _get_ from `current` but _set_ to `modified`.

We reserve two special sub-maps known as the _define-map_ and the _multiplexed-map_ within `node.current` and `node.modified`. These exist for properties that are set using `define()`, and for properties that are co-operatively set by more than one handler.

If there are foreign handlers responsible for deriving properties for a node, this is supported by using double de-referencing to point to a foreign handler's `current` and `modified` maps. In such cases, `handlerPropNames`, `current` and `modified` will end up containing entries that for handlers that aren't described in `handlerSpecifiers`.


### Model

The _model_ maintains the set of all of _nodes_, which will grow and shrink as optional nodes come in and out of existence, and a list containing the _handler-instances_ necessary to derive all properties. Each time the set changes the model must be re-sealed, and the ordered list of _handler-instances_ re-calculated.

The _model_ data structure is therefore as follows:

```
model {
  nodes: {node-id:string -> node};
  handlerInstances: [handler-instance];
}
```


### Handler Instances

_handler-instances_ are ordered within a list such that, if each handler is run in sequence, the properties throughout the model will be in a coherent state. Since not all handlers will need to be re-run each time, an initial set of handlers is determined using `set()` invocations, and any dependent _handler-instances_ are added to the pending list of handlers to be processed.

Each _handler-instance_'s input-properties are stored as _property-specifiers_, being derived from the _relative-property-specifiers_ stored on the corresponding _handler-specifier_ using the `props().resolve()` method. Finally, specialized handlers only run when paired with the right node type.

_handler-instance_ therefore has the following data structure:

```
handler-instance {
  handler: handler;
  node: node;
  nodeType: string;
  inputProperties: [property-specifier];
  dependentHandlers: [handler-instance];
}
```

enabling a simple handler processing loop that looks like this:

```js
Model.prototype._processHandlers() {
  var pendingHandlers = this._getPendingHandlers();

  for(var handlerInstance of this.handlerInstances) {
    if(handler.id in pendingHandlers) {
      for(var i of (handlerInstance.node.nodes || [undefined])) {
        if(!handlerInstance.nodeType || (handlerInstance.nodeType == handlerInstance.node.nodeType)) {
          handlerInstance.handler(handlerInstance.in(i),
            handlerInstance.out(i), handlerInstance.current);
          pendingHandlers.merge(handlerInstance.dependentHandlers);
        }
      }
    }
  }
}
```


### Property Specifiers

The _property-specifiers_ are used to efficiently allow input-properties to be copied into a handlers `input` map. They have the following data structure:

```
property-specifier {
  node: node;
  prop: string;
  as: string;
}
```


## Mechanics

### Ordered Handler List Creation

Here we describe the process by which an ordered list of _handler-instances_ is created. Formally:

```
model.nodes.handlerSpecifiers -> model.handlerInstances
```

This works by converting the various _handler-specifier_ objects, having the form:

```
handler-specifier {
  handler: handler;
  nodeType: string;
  inputs: [relative-property-specifier];
  outputs: [relative-property-specifier];
}
```

into a single list on _handler-instances_, having the form:

```
handler-instance {
  handler: handler;
  nodeType: string;
  inputProperties: [property-specifier];
  dependentHandlers: [handler-instance];
}
```

The main work here is converting `inputs` to `inputProperties` using the `props().resolve()` method, and converting `outputs` to `dependentHandlers` by determining the set of handlers that depend on any of the properties produced by the handler being converted.

Given this `handlerInstances` list, we can create an ordered list on `model.handlerInstances` using the following piece of code:

```
var metDependencies = {};

this.orderedHandlers = [];
while(handlerInstances.length > 0)  {
  for(var handlerInstance of handlerInstances) {
    if(this._dependenciesMet(handlerInstance, metDependencies)) {
      this.orderedHandlers.push(handlerInstance);
      metDependencies[handlerInstance.id] = true;
    }
  }
}
```

When converting _handler-specifiers_ to _handler-instances_, if the node is a regular node rather than a a node-list, and the `nodeType` of the handler doesn't match the `nodeType` of the node, then the handler should be omitted.


### Handler / Node Interaction

The `current` and `modified` maps given to the handler correlate to `current` and `modified` within our _node_ data structure, whereas the `output` map created by the handler becomes the `current` map after the handler has been run. The `input` map, on the other hand, is a temporary map created solely for the handler, using the _property-specifiers_ within `handler-instance.inputProperties`.

After the handler has executed, if any of the output-properties are multiplexed (as denoted by `node.multiplexedProperty`), then these need to be copied into the _multiplexed-map_. Handlers that are writing properties belonging to foreign nodes will need to write any multiplexed properties into the _multiplexed-map_ on that foreign node.


### Optional Nodes

Optional nodes are nodes that are added to and removed from `model.nodes` as `create()` and `dispose()` are invoked. Creating an optional node that contains externally defined child nodes (created using `defineAs()`) will also cause new _nodes_ to be created, but not initially added to `model.nodes`.

This is done by having any new _nodes_ share the definitions of `node.handlerSpecifiers`, `node.handlerPropNames` and `node.multiplexedProperty` with it's template node, only creating unique definitions for `node.current` and `node.modified`.


### Node Lists

_handler-instances_ that are attached to node-lists will either be:

  1. Invoked once per item in the node-list (if the handler **does not have** any list-type output-properties).
  1. Invoked once where `output`, `current` and `modified` are lists of maps (if the handler **does have** any list-type output-properties).


## Performance Implications

The performance implications of needing to make available all properties within per-handler maps is that:

  1. Input-properties all need to be copied into a map before the handler can process them.
  1. Multiplexed output-properties need to be copied into a _multiplexed-map_, but this actually offers us a chance to error if two handlers attempt to provide the same property for the same node.
  1. List-style output-properties require arrays to be created containing `output`, `current` and `modified`.
  1. Getting and setting properties requires double de-referencing.