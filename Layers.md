# Layers CLI UX proposal

## Data model

Layers are referred by their IDs, which is a non-null, positive integer.

The state passed from on command to the next is now a map of layer ID to MultiLineString

## Generators

### Commands

`frame`, `hatched`, `random`, `script`, `line`, `rect`, `circle`

### Proposal

New `-l, --layer ID|new` option. If layer ID doesn't exist yet, it is created. If `new` is passed, a new layer is created with the lowest unused ID. If no `--layer` option is provided, the last target layer is used. If no target layer exists, a new layer with id 1 is created.

### Examples

All of these have the same effect:
```
vpype random --layer 1 show
vpype random --layer new show
vpype random show
```

Here, the frame goes to layer 1:
```
vpype random --layer 1 frame show
```

All of these have the same effect:
```
vpype random --layer 1 frame --layer 2 show
vpype random --layer 1 frame --layer new show
```


## Filters

### Commands

`rotate`, `scale`, `skew`, `translate`, `flatten`


### Proposal

New `-l, --layer ID|all` option. If an ID is passed, the filter affects the corresponding layer only. If layer ID doesn't exist, the command has no effect. If `all` is passed, all layers are affected. If no `--layer` option is provided, `all` is assumed by default.

A new `flatten` command is introduced, with merges all layers into a single one with ID = 1.

### Rejected alternatives

If no `--layer` option is provided, the active layer is assumed. Although this behaviour might occasionally be useful, it's "magical" behaviour is not use friendly.


### Example

Only the frame is enlarged:
```
vpype random -a 10cm 10cm frame --layer 2 scale --layer 2 1.05 1.05 show
```


## Block processors

### Commands
`grid`, `repeat`


### Proposal

These commands are unchanged. The block's command individually control the layer they affect.


### Rejected alternatives

A block counter variable is introduced and accepted by most commands' `--layer` option, such this this is possible:
```
vpype begin grid 3 3 random --layer COUNTER end show
```
It would be unclear how to deal with nested blocks. Also, the behaviour of the counter is not evident (row or column major?)

A `--multilayer` option is added to block processors, so that each iteration is sent to a new layer, eg.:
```
vpype begin repeat -n 10 --multilayer random end show
```
It is unclear how to deal with conflicting `--layer` options in the block.


## Input

### Commands

`read`


### Proposal

Same as [Generators](#generator). Specifically, a single SVG file is accepted, and its content is loaded in a single existing or new layer. Multiple `read` commands are used to load multiple files in a multilayer pipeline.

### Rejected alternatives

A `--keep-layers` argument is added to `read`, which would keep the SVG existing layer. It is unclear if there exists SVG import libraries supporting layers. It s unclear how to deal with the mapping of "arbitrary layer name" to a layer ID.

The `read` command accept multiple file path arguments, each of which would be loaded to a different layer, e.g.:
```
vpype read layer1.svg layer2.svg layer3.svg show
```
This is rather elegant in most cases where `read` is the first command, as layers can be initialised with ID 1, 2, 3, etc., but the behaviour would be hard to define in case the `read` command is used further down in the pipeline, when layers already exist. Plus, variadic argument are not supported by the Click library and, generally, not convenient with pipeline CLI user interface.

The `read` command accepts multiple `--to-layer ID|new FILEPATH options and no argument, e.g.:
```
vpype --to-layer 1 layer1.svg --to-layer 2 layer2.svg --to-layer 3 layer3.svg show
```
This alternatives addresses most of the issues of the previous alternative, but doesn't gracefully reduce to a simple default case, e.g. `vpype --to-layer new file.svg` becomes the minimum version. Also, it is rather verbose and marginally more elegant than multiple read commands.

## Output

### Commands

`write`

### Proposal

By default, `write` creates a InkScape multilayer SVG with a different colour per layer, using IDs as layer name, which conveniently ties with the official AxiDraw control plugin. A `-b|--black` option is added to have all layers in black instead. A `-m|--merge-layer` option is added, to merge everything into a single layer.


## Display

### Commands

`show`


### Proposal:

By default, each layer is displayed in a different colour.

A `--legend` option is added to display a legend to display the layer IDs and their corresponding colour (incompatible with the `--colorful` option.