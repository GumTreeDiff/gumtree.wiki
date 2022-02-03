In this page you will find the list and documentation of all GumTree clients.

# Diff clients

All diff clients accept the following options:
- `-g TREE_GENERATOR_ID` to force GumTree to use a specific tree generator
- `-m MATCHER_ID` to force GumTree to use a specific matcher
- `-M PROPERTY VALUE` add a matcher property, available: `bu_minsim`, `bu_minsize`, `st_minprio`, `st_priocalc`, `cd_labsim`, `cd_maxleaves`, `cd_structsim1`, `cd_structsim2`, `xy_minsim`

## WebDiff

Usage: `gumtree webdiff PATH1 PATH2`

Description:
webdiff starts a webserver that displays a diff between two files or two directories.

Other options:
- `--port PORT` change the server port (default `4567`)

## SwingDiff 

Usage: `gumtree swingdiff PATH1 PATH2`

Description:
swingdiff displays the diff between two files using the Swing java UI toolkit.

## TextDiff 

Usage: `gumtree textdiff PATH1 PATH2`

Description:
`textdiff outputs the diff between two files in a textual format.

Other options:
- `-f FORMAT`: change the format (default `TEXT`), available `TEXT`, `XML`, `JSON`.
- `o FILE`: change the output file (default `stdout`).

## DotDiff 

Usage: `gumtree dotdiff PATH1 PATH2`

Description:
`dotdiff` outputs the diff between two files in GraphViz's dot format, that can then be transformed using the `dot` command to SVG, PDF, ... See [graphviz](https://graphviz.org).

# Utilities

## List

List GumTree's matchers, tree generators, properties and clients.

Usage `gumtree list ELEMENTS`. Available elements are `MATCHERS`, `GENERATORS`, `PROPERTIES`, `CLIENTS`.

## Parse

Usage: `gumtree parse PATH`

Description:
parse outputs the AST contained in the given file.

Options:
- `-g TREE_GENERATOR_ID` to force GumTree to use a specific tree generator