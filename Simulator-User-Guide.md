Simulator User Guide
====================

The project is structured using Python packages and modules. Modules are used to hold function definitions and statements, while packages are used to group modules together.

The three modules that form it can be used independently from each other.
They are:

* Generation package
* Simulation package
* Aggregation package

Configuration files
-------------------

We designed most of our modules so that they can be fully configured and run without requiring any modification to the code. They contain a `run` function that takes a single parameter as input (a string representing the path to the configuration file) and returns nothing. Configuration files are written according to the INI format. This format is made of keys (or properties) grouped in sections. Each key has a name and a value, and it is defined using the syntax `name = value` or `name: value`. Each key takes a single line. Keys can be grouped in sections, by writing the name of the section inside square brackets before the keys. Sections can be used to group keys. To create a section, use the syntax `[section_name]`. Section and key names are case-insensitive. The order of sections and keys is has no semantic relevance. All keys written after the declaration of a section are part of it. A section ends where another one begins. Different sections can hold keys with the same name. Lines starting with a semicolon `;` identify a comment. There are no in-line or multi-line comments.

Generation package
------------------

The generation package contains the following modules:

* `shared_functions.py`  contains function definitions shared by the other modules
* `netw_creator.py`  generates random networks, imports network graphs, assigns node roles, positions nodes, couples pairs of networks together, draws coupled networks, exports network graphs enriched with information
* `batch_instance_creator.py`  uses the module `netw_creator.py` to produce a batch of coupled networks that span all possible configurations obtainable by combining a sets of user-provided options
* `geo_com_map_parser.py`  imports a GeoJSON file representing the communications network, elaborates it and exports a GraphML file that can be imported by `netw_creator.py`
* `geo_pow_map_parser.py`  imports a GeoJSON file representing the power grid, elaborates it and exports a GraphML file that can be imported by `netw_creator.py`
* `test_netw_creator.py`  contains unit tests for the module `netw_creator.py`

The most important module of this package is `netw_creator.py`. Its configuration file is composed of five sections: `paths`, `build_a`, `build_b`, `build_inter` and `misc`. Not all keys are indispensable, some will assume a default value if not specified, or are only needed when another key assumes a particular value.

***

Section ***paths*** contains a single key:

**netw_dir**  string, mandatory, it is the path of the folder where the generated networks will be saved, it can be absolute or relative and supports both slashes `/` and backslashes `\backslash`

***

Section ***build_a*** contains keys used for the construction of the power grid:

**name**  string, mandatory, it is the name of the power grid, it becomes a property of the graph and it is used to name the file representing the network

**model**  string, mandatory, it is the model used to generate the power grid; it can assume these values:

-   **random_regular**, indicating to create a random regular graph; if this option is chosen, then the keys “nodes” and “degree” must be defined

-   **barabasi_albert**, indicating to use the Barabási-Albert model to create the graph; if this option is chosen, then the keys “nodes” and “m” must be defined

-   **rt_nested_smallworld**, indicating to use the RT-nested-Smallworld model to create the graph; if this option is chosen, then the keys “nodes”, “avg_k”, “d_0” and “q_rw” must be defined, and either the keys “alpha” and “beta” or the keys “K_clst” and “p_1” must be defined; see the description of the model \[sec:rt_nested_smallworld\]

-   **user_defined_graph**, indicating to import a graph provided by the user for the power grid; if this option is chosen, then the keys “user_graph_fpath” and “preassigned_roles_fpath” must be defined

**nodes**  integer, mandatory, it is the number of nodes in the power grid

**degree**  integer, mandatory if `model == random_regular`, it is the degree of each node in a random regular graph

**m**  integer, mandatory if `model == barabasi_albert`, it is the namesake parameter of a Barabási-Albert model

**subnets**  integer, mandatory if `model == rt_nested_smallworld`, it is the number of subnets to create using the RT-nested-Smallworld model

**avg_k**  float, mandatory if `model == rt_nested_smallworld`, it is the expectation of the geometric distribution from which the number of nodes selected as candidates for a rewire is picked

**d_0**  integer, mandatory if `model == rt_nested_smallworld`, it is the threshold for distance between node numbers (ids) used when rewiring

**q_rw**  float, mandatory if `model == rt_nested_smallworld`, it is the probability of actually rewiring an edge of a node chosen for rewiring

**alpha**  float, optionally mandatory if `model == rt_nested_smallworld`, it is the probability of deciding to rewire a node, when the previous node was not rewired; if this key is defined, then “beta” must be defined as well; if this key is not defined, both “K_clst” and “p_1” must be defined instead

**beta**  float, optionally defined if `model == rt_nested_smallworld`, it is the probability of deciding to not rewire a node, when the previous node was rewired

**K_clst**  float, optionally defined if `model == rt_nested_smallworld`, it is the average size of the clusters of nodes chosen for rewiring; if this key is present, then “p_1” must be defined as well; if this key is not defined, both “alpha” and “beta” must be defined instead

**p_1**  float, optionally defined if `model == rt_nested_smallworld`, it is the steady-state probability of a node being chosen for rewiring

**preassigned_roles_fpath**  string, optionally defined, it is the path of a JSON file used to specify the roles of nodes and fix it so that they will not be assigned a different one

**user_graph_fpath**  string, mandatory if `model == user_defined_graph`, it is the path to the graph file to import; only the GraphML format is currently supported

**roles**  string, mandatory, it defines how to assign roles to nodes that are lacking a preassigned role, uses the keys “generators”, “transmission_substations” and “distribution_substations”; it can assume the following values

-   **same** stating that all nodes without a preassigned role will be assigned the role *power*

-   **random_gen_transm_distr** stating that each node without a preassigned role will have a randomly assigned role chosen between *generator*, *distribution_substation* and *transmission_substation*

-   **subnet_gen_transm_distr** optionally defined if `model == rt_nested_smallworld`, it indicates that the roles of *generator*, *distribution_substation* and *transmission_substation* will be evenly distributed between each subnet in the power grid; this option can only be chosen if the key “user_graph_fpath” is absent (the two functionalities are currently incompatible)

**generators**  integer, mandatory if `roles != same`, it is the number of generator roles to assign, excluding the ones that have a preassigned role

**transmission_substations**  integer, mandatory if `roles != same`, it is the number of transmission substation roles to assign, excluding the ones that have a preassigned role

**distribution_substations**  integer, mandatory if `roles != same`, it is the number of distribution substation roles to assign, excluding the ones that have a preassigned role

**layout**  string, mandatory, it is the layout used to position the nodes; uses the keys “span”, “center_x” and “center_y”; it can assume these values:

-   **random** indicating to place the nodes uniformly at random in a square area

-   **circular** indicating to arrange the nodes in a circumference

-   **spring** indicating to use the Fruchterman-Reingold force-directed algorithm to organize the nodes in an aesthetically pleasing way, so that edges are of similar length and there are as few crossing edges as possible

**span**  float, fully optional, defaults to 1.0, it is the length of the side of the square area containing nodes arranged using any layout

**center_x**  float, fully optional, defaults to half the size of the key “span”, it is the x coordinate of the center of the square area containing nodes arranged using any layout; if this key is defined, then “center_y” must be defined as well

**center_y**  float, fully optional, defaults to half the size of the key “span”, it is the y coordinate of the center of the square area containing nodes arranged using any layout

***

Section ***build_b*** contains keys used for the construction of the communications network:

**name**  string, mandatory, it is the name of the communications network, it becomes a property of the graph and it is used to name the file representing the network

**model**  string, mandatory, it is the model used to generate the communications network; it can assume these values:

-   **random_regular**, indicating to create a random regular graph; if this option is chosen, then the keys “nodes” and “degree” must be defined

-   **barabasi_albert**, indicating to use the Barabási-Albert model to create the graph; if this option is chosen, then the keys “nodes” and “m” must be defined

-   **user_defined_graph**, indicating to import a graph provided by the user for the power grid; if this option is chosen, then the keys “user_graph_fpath” and “preassigned_roles_fpath” must be defined

**nodes**  integer, mandatory, it is the number of nodes in the communications network

**degree**  integer, mandatory if `model == random_regular`, it is the degree of each node in a random regular graph

**m**  integer, mandatory if `model == barabasi_albert`, it is the namesake parameter of a Barabási-Albert model

**user_graph_fpath**  string, mandatory if `model == user_defined_graph`, it is the path to the graph file to import; only the GraphML format is currently supported

**roles**  string, mandatory, it defines how to assign roles to nodes that are lacking a preassigned role, uses the keys “relays” and “control_centers”; it can assume the following values

-   **same** stating that all nodes without a preassigned role will be assigned the role *communication*

-   **random_gen_transm_distr** stating that each node without a preassigned role will have a randomly assigned role chosen between *relay* and *control_center* item **relay_attached_controllers** stating that a network of relay nodes is created first, and then control center nodes are attached to it

**relays**  integer, mandatory if `roles != same`, it is the number of relay roles to assign, excluding the ones that have a preassigned role

**control_center**  integer, mandatory if `roles != same`, it is the number of control center roles to assign, excluding the ones that have a preassigned role

**layout**  string, mandatory, it is the layout used to position the nodes; uses the keys “span”, “center_x” and “center_y”; it can assume these values:

-   **random** indicating to place the nodes uniformly at random in a square area

-   **circular** indicating to arrange the nodes in a circumference

-   **spring** indicating to use the Fruchterman-Reingold force-directed algorithm to organize the nodes in an aesthetically pleasing way, so that edges are of similar length and there are as few crossing edges as possible

**span**  float, fully optional, defaults to 1.0, it is the length of the side of the square area containing nodes arranged using any layout

**center_x**  float, fully optional, defaults to half the size of the key “span”, it is the x coordinate of the center of the square area containing nodes arranged using any layout; if this key is defined, then “center_y” must be defined as well

**center_y**  float, fully optional, defaults to half the size of the key “span”, it is the y coordinate of the center of the square area containing nodes arranged using any layout

***

Section ***build_inter*** contains keys used for the construction of the interdependency network:

**name**  string, mandatory, it is the name of the interdependency network, it becomes a property of the graph and it is used to name the file representing the network

**model**  string, mandatory, it is the model used to create the interdependency network; it uses the keys “n”, “m”, “k”; it can assume these values:

-   **n_to_n**, indicating to create reciprocal dependencies so that each node in a network depends on `n` nodes in the other network; this option can be chosen to realize the *one-to-one* dependency model; if this option is chosen, then the key “n” must be defined

-   **m_to_n**, indicating to create directional dependencies so that each node in the power grid depends on `m` nodes in the communications network and each node in the communications network depends on `n` nodes in the power grid; if this option is chosen, then the keys “n” and “m” must be defined

-   **k_to_n**, indicating to create directional dependencies, `k` is the number of control centers supporting each power node, `n` is the number of power nodes that each control center supports; if the power grid or the communications network were assigned specific roles, then these roles are used to create a more realistic dependency assignment; this option can be chosen to realize the plain *k-to-n* dependency model as well as the HINT dependency model; if this option is chosen, then the keys “k” and “n” must be defined

**nodes**  integer, mandatory, it is the number of nodes in the communications network

**n**  integer, mandatory, it represents the namesake parameter of the model specified by key “model”, its exact meaning depends on the model used

**m**  integer, mandatory if `model == m_to_n`, it is the number of communication nodes supporting a single power node

**k**  integer, mandatory if `model == k_to_n`, it is the number of control centers supporting each power node

**prefer_nearest**  boolean, optionally defined if `model == k_to_n`, it indicates whether or not to use the position of nodes to assign dependencies; if set to true, then nodes will depend upon the closest node of the other network that has a suitable role (e.g. a communication node will depend on the closest distribution substation for its power supply)

**com_access_points**  integer, optionally defined if `model == k_to_n`, defaults to 1, it is the number of relays that a power node depends upon

**produce_max_matching**  boolean, fully optional, it indicates whether or not to produce a maximum matching of the interdependency graph; if set to true, then the key “max_matching_name” must be defined and both the interdependency graph and its maximum matching will be saved (each in its own file)

**max_matching_name**  string, mandatory if key `max_matching_name` is defined, it is the name used to save the file representing the interdependency graph produced by the maximum matching algorithm

***

Section ***misc*** contains a single key:

**seed**  integer, mandatory, it is the seed used to initialize random number generators, it affects the generation of all networks

### Example 1

The first example consists of Listing 1. It shows how to write a configuration file for `netw_creator.py` to generate a coupled synthetic network. The RT-nested-Smallworld model is used to create the power grid, while the Barabási-Albert model is used for the communications network. The two networks are connected using the k-n dependency model. The result is shown in Figure 1. The thicker stub indicates that a nodes is “depended upon”. Nodes are named with a letter indicating their role, followed by a number:

* **G**  stands for generator
* **T**  stands for transmission substation
* **D**  stands for distribution substation
* **R**  stands for relay
* **C**  stands for control center

```INI
[paths]
netw_dir = ../Simulations/test_rt

; section describing the power network
[build_a]
name = A
model = rt_nested_smallworld
nodes = 20
subnets = 2
d_0 = 2
avg_k = 3
q_rw = 0.5
alpha = 0.2
beta = 0.2
; assign roles randomly, but evenly among subnetworks
roles = subnet_gen_transm_distr
; in the specified quantities
generators = 2
transmission_substations = 8
distribution_substations = 10
; place nodes in a circle
layout = circular
span = 1

; section describing the communications network
[build_b]
name = B
model = barabasi_albert
m = 3
; nodes = relays + controllers (look below)
roles = relay_attached_controllers
; a Barabasi-Albert network of 19 relays is created
relays = 19
; a single controller is attached to the network of relays
controllers = 1
; use the Fruchterman-Reingold algorithm to place the nodes
layout = spring
span = 1

; section decribing the interdependency network
[build_inter]
name = Inter
; use the k-n interdependency model
dependency_model = k-to-n
; this must hold, k * #power nodes = n * #controllers
k = 1
n = 20
com_access_points = 1
prefer_nearest = True
produce_max_matching = False

[misc]
seed = 128
```
**Listing 1:** Example configuration file for the coupled network generator using the RT-nested-Smallworld model

![Generation example](http://s20.postimg.org/scix9jxi5/Generation_example.png)

**Figure 1:** Coupled network system created using the configuration file in Listing 1

### Example 2

The second example shows how to import a power grid created externally, assign roles to its nodes and couple it with a synthetic communications network. Listing 2 shows the main configuration file. The power grid we want to import is described by Listing 3. It is saved in GraphML format, which describes the topology as well as the position of nodes. Information about node roles could be saved in the same GraphML file, but it can also be provided by a separate JSON file. In this case, we used the JSON file shown in Listing 4. If we generated the power network from scratch, then using a separate file to fix node roles would have been the only option. The communications network is generated as a random regular graph of degree two (a ring), and its roles are assigned randomly. Finally, the networks are coupled using the 1-to-1 interdependency model. The result is shown in Figure 2. Notice that nodes got renamed according to their role.

```INI
[paths]
netw_dir = ../Simulations/test_import/generated_nets

[build_a]
name = A
model = user_defined_graph
user_graph_fpath = ../Simulations/test_import/power.graphml
; read the assignment of roles for specific nodes
preassigned_roles_fpath = ../Simulations/test_import/fixed_pow_roles.json
; do not assign any other roles
roles = random_gen_transm_distr
generators = 0
transmission_substations = 0
distribution_substations = 0
; no layout, use positions specified in the graph

[build_b]
name = B
model = random_regular
degree = 2
; nodes = relays + controllers (look below)
roles = random_relay_controller
relays = 2
controllers = 1
layout = circular
span = 1
center_x = 2.0
center_y = 0.5

[build_inter]
name = Inter
dependency_model = n-to-n
n = 1

[misc]
seed = 128
```
**Listing 2:** Example configuration file for the coupled network generator importing a graph

```XML
<?xml version='1.0' encoding='utf-8'?>
<graphml xmlns="http://graphml.graphdrawing.org/xmlns"
xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
xsi:schemaLocation="http://graphml.graphdrawing.org/xmlns
 http://graphml.graphdrawing.org/xmlns/1.0/graphml.xsd">

	<key attr.name="role" attr.type="string" for="node" id="d3" />
	<key attr.name="x" attr.type="double" for="node" id="d2" />
	<key attr.name="y" attr.type="double" for="node" id="d1" />
	<key attr.name="name" attr.type="string" for="graph" id="d0" />

	<graph edgedefault="undirected">
	<data key="d0">A</data>
	<node id="N0">
		<data key="d1">0.25</data>
		<data key="d2">0.25</data>
	</node>
	<node id="N1">
		<data key="d1">0.5</data>
		<data key="d2">0.5</data>
	</node>
	<node id="N2">
		<data key="d1">0.75</data>
		<data key="d2">0.75</data>
	</node>

	<edge source="N0" target="N1" />
	<edge source="N1" target="N2" />
	</graph>

</graphml>
```
**Listing 3:** Example graphml file used to describe a network as a graph

```JSON
{
"N0": "generator",
"N1": "transmission_substation",
"N2": "distribution_substation"
}
```
**Listing 4:**Example JSON file for fixing node roles

![Import example](http://s20.postimg.org/pu1tmm15p/Import_Example.png)

**Figure 2:** Coupled network system obtained using the configuration file in Listing 3. The network on the left has been imported from Listing 5, and its nodes have the roles specified in Listing 6. The network on the right has been generated.

Simulation package
------------------

The simulation package contains the following modules:

* `cascades_sim.py`  imports coupled networks, performs an attack, simulates cascading failures and saves statistics
* `batch_sim_runner.py`  uses `sim_cascades.py` to run a batch of simulations on coupled networks that cover all possible configurations obtainable by combining a sets of user-provided options
* `test_cascades_sim.py`  contains unit tests for the module `cascades_sim.py`
* `plot_sim_steps.py`  draws the evolution of coupled networks during the cascading failures

The most important module of this package is `cascades_sim.py`. Its configuration file is composed of two sections: `paths` and `run_opts`. Not all keys are indispensable, some will assume a default value if not specified, or are only needed when another key assumes a particular value. Paths can be absolute or relative and supports both slashes `/` and backslashes `\`.

***

Section ***paths*** contains keys relative to input and output files:

**netw_dir**  string, mandatory, it is the path of the folder where the generated networks are stored

**netw_a_fname**  string, mandatory, it is the path of the GraphML file containing the representation of the power grid

**netw_b_fname**  string, mandatory, it is the path of the GraphML file containing the representation of the communications network

**netw_inter_fname**  string, mandatory, it is the path of the GraphML file containing the representation of the interdependency network

**results_dir**  string, mandatory, it is the path of the folder where the simulation results will be saved

**run_stats_fname**  string, mandatory, it is the name of the tsv file to create to save statistics about the simulation; this file will be placed inside the folder specified by the key “results_dir”

**end_stats_fpath**  string, optional, it is the path of a tsv file used to gather statistics from different simulations runs and facilitate the aggregation of results; a single line containing the most relevant statistics of this run will be appended to this file

***

Section ***run_options*** contains keys relative to the simulation itself:

**attacked_netw**  string, mandatory, it is the name of the network to attack, that can be either the power grid or the communications network

**attack_tactic**  string, mandatory, it is the tactic used to choose the nodes to attack; it can assume these values:

-   **targeted**, indicating to target a list of specific nodes; if this option is chosen, then the key “target_nodes” must be defined

-   **random**, indicating to pick a certain number of nodes uniformly at random; if this option is chosen, then the key “attacks” must be defined

-   **betweenness_centrality**, indicating to pick a certain number of nodes, preferring those that rank higher according to the betweenness centrality metric in their network; if this option is chosen, then the key “attacks” must be defined

-   **most_intra_used_generators**, indicating to pick a certain number of generators, preferring those that are connected to the most nodes in the power grid

-   **most_intra_used_transm_subs**, indicating to pick a certain number of transmission substations, preferring those that are connected to the most nodes in the power grid

-   **most_intra_used_distr_subs**, indicating to pick a certain number of distribution substations, preferring those that are connected to the most nodes in the power grid

-   **most_inter_used_distr_subs**, indicating to pick a certain number of distribution substations, preferring those that support the largest number of nodes in the communications network

**attacks**  integer, mandatory if `attack_tactic != targeted`, it is the number of nodes to attack in the chosen network

**target_nodes**  string, mandatory if `attack_tactic == targeted`, it is the list of nodes to attack in the chosen network, specified by their id and separated by a whitespace character “ ”

**intra_support_type**  string, mandatory, it is the type of support that a node needs to receive from its network in order to be considered operative; it can assume these values:

-   **giant_component**, indicating that the node needs to be part of the giant component of its network, that is the largest cluster in the network; if there are two clusters of the same size, they are sorted and the first is picked

-   **cluster_size**, indicating that the node must be part of a cluster above a certain size (containing more than a minimum of nodes); if this option is chosen, then the key “min_cluster_size” must be defined

-   **realistic**, indicating that the node must meet the criteria indicated by our model

**min_cluster_size**  , integer, mandatory if `intra_support_type == cluster_size`, it is the minimum number of nodes that a cluster must contain for its nodes to be considered operative

**inter_support_type**  string, mandatory, it is the type of support that a node needs to receive from the other network in order to be considered operative; it can assume these values:

-   **node_interlink**, indicating that the node must have a dependency link with the other network (another node to depend upon)

-   **realistic**, indicating that the node must meet the criteria indicated by our model

**save_death_cause**  boolean, optional, defaults to false, it indicates whether or not to save additional statistics detailing the reasons for node failure

**seed**  integer, mandatory, it is the seed used to initialize the random number generators used during the simulation

### Example

This example shows how to write a configuration file for `sim_cascades.py` to run a simulation using our model for cascading failures. Listing 5 shows the configuration file, Listing 6 shows the log printed by the simulator when running.

```INI
[paths]
netw_dir = ..\Simulations\test_2\example_2
netw_a_fname = A.graphml
netw_b_fname = B.graphml
netw_inter_fname = Inter.graphml
results_dir = ..\Simulations\results\run_0
run_stats_fname = run_0_stats.tsv
end_stats_fpath = ..\Simulations\results\group_0_stats_0.tsv

[run_opts]
attacked_netw = A
attack_tactic = targeted
target_nodes = D2
intra_support_type = realistic
inter_support_type = realistic
save_death_cause = True
seed = 128
```
**Listing 5:** Example configuration file for running the simulator

```Text
conf_fpath = ../Simulations/test_2/example_sim.ini
Time 1) 1 nodes of network A failed because of initial attack: ['D2']
Time 4) 2 nodes of network B failed for lack of inter support: ['R1', 'R18']
Time 6) 2 nodes of network A failed for lack of inter support: ['D3', 'D5']
Time 8) 1 nodes of network B failed for lack of inter support: ['R14']
```
**Listing 6:** Log printed by the simulator the simulator

Aggregation package
-------------------

The aggregation package contains the following modules:

* `result_aggregator`  aggregates statistics produced when running a batch of simulations
* `plot_results`  draws a plot detailing the aggregated results of one or more batches of simulations
* `plot_result_bars`  draws a plot detailing the specific causes of nodes failures using a subset of the aggregated results

This module currently uses no configuration files. User variables that need to be changed inside the modules are documented with code comments. This package started as a collection of tools for internal use only, but it is being cleaned up for its public release.
