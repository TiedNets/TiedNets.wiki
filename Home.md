Overview of the pipeline
=============

TiedNets is intended to be a pipeline of tools that can be used in succession. Each tool has an input format and an output format. These tools can also be used independently, provided the input conforms to the expected format.

There are three stages in the pipeline, each with its set of tools:

-   generating coupled synthetic networks and importing real ones

-   running simulations for different failure models

-   retrieve and aggregate results of multiple simulations

The first set of tools is used to generate interdependent synthetic power and communication networks, to import real ones, and to make them suitable for our experiments. The second set is for simulating the effects of failures in interdependent networks, according to the failure propagation dynamics of different interdependency models. The third set is constituted by the automation tools to gather the results of our simulations and aggregate them for statistical analysis.

An additional constraint is that tools used in the pipeline must be suitable for running thousands of simulations, requiring minimal user intervention.

### Network representation

Each of the interdependent networks can be represented by its own graph. In theoretic explanations, we called the power grid graph `G_{pow}` and the communications network graph `G_{com}`. However, throughout the software the power grid is called `A` while the communications network is called `B`. Dependencies between the two networks are represented by sets of arcs. Formally, these arcs need to be part of their own graph. This third graph is accessory to the other two graphs, it contains all their nodes, but none of their arcs. The only arcs present in this graph, called `Inter`, are the arcs representing dependencies between the power and communications networks. Figure 1 shows how we build our representation of interdependent networks.

![Network representation diagram](http://s20.postimg.org/mvmh9xzz1/Network_representation.png)
**Figure 1.** Composite representation of interdependent networks.

Each graph is saved to its own file. The graphs are meant to be used together rather than merged in a single graph. This approach has the advantage that it lets us create and analyze each network independently. Overall, data duplication is kept minimal, even though nodes in `A` and `B` also appear in `Inter`, most of the information related to those nodes, such as their role and position, is omitted in `Inter`.

Generation package
------------------

The first stage of the pipeline for simulating cascading failures deals with the generation of interdependent networks. We found no ready-made tool to create and export such networks. Some software libraries could be used to create random graphs, but only a few covered the range of topologies we needed: [iGraph](http://igraph.org/) (C), [JGraphT](http://jgrapht.org/) (Java) and [NetworkX](https://github.com/networkx/networkx) (Python). We picked NetworkX as it has very good tutorials, a comprehensive documentation and overall it appears to be the most intuitive to use. Another reason for preferring this library over others is that its license ([BSD](https://www.tldrlegal.com/l/bsd3)) poses fewer restrictions on what we can do with it.

NetworkX can generate topologies suitable for communications networks, using the [Barabási-Albert model](https://en.wikipedia.org/wiki/Barab%C3%A1si%E2%80%93Albert_model), and it also provides a model that is suitable for power grids, the [Watts-Strogatz model](https://en.wikipedia.org/wiki/Watts_and_Strogatz_model). However, it does not provide the RT-nested-Smallworld model, a newer and more accurate model for power grids. We could not find any available implementation for that model, so we implemented it on our own. The generator package we developed contains a Python module that can be configured to create various couples of interdependent power and communications networks. For our simulations, we also needed to import real networks stored in data formats used by Geographic Information Systems (GIS) and turn them into graphs that could be used for simulations. We implemented a way of importing topologies and other details from [GeoJSON](http://geojson.org/) files exported from GIS software. The generation package allows to couple a real network with a synthetic one. This can be useful if only one of the two networks is known (e.g., only the power grid). However, in our experiments, we avoided mixing synthetic networks with real networks.

The topology of a network only indicates what nodes are part of the network and how they are connected. The output of graph generation models does not provide any indication about the position of nodes, nor does it specify the role of each node. Additional work is needed to create (or import) all the supplementary information characterizing our networks. Positions and roles can imported automatically or assigned according to different patterns, that can be specified separately for the power and communications networks. There is also the option of assigning a specific role to some (or all) nodes in a network.

Once the networks have been generated (or imported) and enriched with the desired features, their interdependencies can be created. Our generation module supports multiple strategies for dependency assignment, such as the one-to-one model and the k-n model. Basic rules set by interdependence models can be complemented with additional rules for establishing dependencies between nodes with a particular role, or positioned nearby.

It is possible to minimize the loss of information when converting a k-n dependency assignment to a one-to-one interdependency, using the maximum matching algorithm. The generation model offers the option to generate the interdependency graph as well as its maximum matching. This eliminates the need to calculate the matching at the time of the simulation, and ensures the chosen matching is the same for every simulation run.

### Output format

We had to decide how to make the results of the first stage of the pipeline (network creation) available to the next stage (simulation). We decided to adopt an exchange format to save the generated graphs, making them available in case we wanted to examine them or run more simulations later. Our format of choice for graph representation is [GraphML](http://graphml.graphdrawing.org/). It is a XML-based open specification providing semantics to represent graphs, multigraphs and nested graphs . It supports for the semantic definition of custom attributes for graph nodes and edges (better than plain XML syntax). This format is well supported by the NetworkX library, which can use it to export graphs and import them back without loss of information.

Simulation package
------------------

The second stage of our pipeline is the execution of the actual simulations. Most available network simulators are suited for performance analysis of communications networks only, but not tailored for simulating a power grid. Moreover, they tend to have a fine-grain level of detail, requiring the user to specify the precise network protocol and link used for the communication between two nodes. We needed an high level representation and none of them offered any of the cascading failure models we needed. Therefore, if we used one of the existing networks simulators, we would have had to bypass its complexities and implement the cascading failure mechanics by ourselves. Given these inconveniences, we opted for building our own simulator, leveraging on the same graph library we used for creating networks in the first stage, NetworkX. In fact, NetworkX provides many of the algorithms we needed to analyze the graphs, calculate metrics and find paths. The core algorithms for failure propagation are explained here TODO PAGE.

### Output format

When a simulation is running, there is the option of printing a log and the possibility of saving intermediate network states. At the end of each simulation run, we need to save the statistics of that run in a way that makes it possible to aggregate them with the statistics of the other runs. We noticed that data gathered at the end of each simulation can fit a tabular structure and searched a simple file format with such a structure. The main requirement for this exchange format was that data had to be organized for easy processing with statistical tools. We picked the [tsv](http://www.iana.org/assignments/media-types/text/tab-separated-values) (tab-separated-values) format , which uses the “tab” character to separate cells of the table. Tsv is well supported by many statistical tools and it can be easily imported in spreadsheet applications such as Excel and Calc. An alternative would have been the similar csv (comma-separated-values) format, which is not fully standardized, and requires more escaping.

Aggregation package
-------------------

The third and final stage of our pipeline deals with the aggregation of results, the calculation of statistics and the creation of plots. We noticed the availability of good quality libraries for numerical calculus, statistics and plotting for the Python language. For aggregating the simulation data we picked [NumPy](http://www.numpy.org/), because it makes it easy to read tsv files and calculate statistics on their columns. For plotting, we chose [Matplotlib](http://matplotlib.org/), another Python library, as it can create all the kinds of plots we needed and because it is compatible with NumPy data structures. Since we used the Python language for the first two stages of the pipeline, it made sense to use it for the last stage at well. Matlab could have been used as an alternative to both libraries, but it is not freely available, and not significantly easier to use than NumPy and Matplotlib. Gnuplot could have replaced Matplotlib, but it has more or less the same features, while the latter has the advantage that it can render NumPy data structures directly.
