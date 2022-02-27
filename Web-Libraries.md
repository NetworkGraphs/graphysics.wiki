# Active
* [Vis.js (Graphviz)](https://visjs.org/) : Canvas, Layout, interactive

Network module, canvas rendering, physics included, modular. limited interactivity (no context menu,no editing of view characteristics). User cannot fix nodes position. Library requires app dev for integration. Despite the active c++ Graphviz project, the js version is considered a hack (port not clean design) by the author, and link to the follow up project [Dagre](https://github.com/dagrejs). Nevertheless it is widely used and even has a wasm (web accelerated) version. [Graphviz wasm forum](https://forum.graphviz.org/t/graphviz-wasm-2-44-0/38), [graphviz-wasm](https://github.com/CyberhavenInc/graphviz-wasm), [npm graphvizlib.wasm](https://www.npmjs.com/package/@hpcc-js/wasm)

* [Cytoscape](https://js.cytoscape.org/) : Canvas, interactive

Graph theory (network) library for visualisation and analysis. Canvas based. Cytoscape is a java based framework and the js front end has limited functionnalities, it is nevertheless a framework that allows all sorts of plugis ([Dagre](https://github.com/cytoscape/cytoscape.js-dagre), [Cola](https://github.com/cytoscape/cytoscape.js-cola),...) for layouting and other interactivity features.
* [Sigma.js](http://sigmajs.org/) : WebGL or Canvas, json gexf import, pan zoom highlight, 9k Stars

Facilitates web integration by importing standard graph formats (json, gefx), rendering based (webGL or Canvas). Interactivity limited to pan zoom and highlight of neighbor clusters, the user cannot move the nodes.
* [WebCola](https://github.com/tgdwyer/WebCola) : SVG d3, constraint based layout, interactive, MIT, 1.5 K stars

WebCola is a js Constrained Layout developed by a Australian research Lab [IALab](https://ialab.it.monash.edu/), 2D and 3D using three.js, support of grouping, constraints for no-overlap, stable dynamics, no context menu. WebCola is a js MIT rewrite of libcola which is a C++ lib part of LGPG [adaptagrams](http://www.adaptagrams.org/) libs which are used by Graphviz, Inkscape,...
* [yFiles for html](https://www.yworks.com/products/yfiles-for-html): Commercial, Complex licensing, Html5 and svg, Fully configurable, interactive

Advanced layout algos configuration, Hierarchical grouping, multiple sorts of diagrams and routing techniques. No neighborhood based interactivity (e.g. highlight neighbors). Prohibitively Complex licensing unusual for for Front end js webapps.

# Deprecated
* [Dagre](https://github.com/dagrejs) : SVG d3, Layout, interactive, dot language, 2.3k + 2.8k stars

[interactive demo](https://dagrejs.github.io/project/dagre-d3/latest/demo/interactive-demo.html) zoom pan, style in dot, [exploration demo](http://cs.brown.edu/people/jcmace/d3/graph.html?id=small.json) with interactive context menu, multiple selections (neighbors, paths,...), partial layouting. Dagre is used by Cytoscape, TensorFlow,... CSS styling through d3.

