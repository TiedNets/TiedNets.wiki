Several models have been proposed to study the spreading of failures in interdependent networks. Most of these works focus on the power grid and the communications network, and share a common framework according to which both networks can be represented as undirected graphs. In particular, the power grid is modeled as a graph *G<sub>pow</sub> = (V<sub>pow</sub>, E<sub>pow</sub>)*, while the communications network as a graph *G<sub>com</sub> = (V<sub>com</sub>, E<sub>com</sub>)*. Dependencies between nodes in the different networks are represented as a set *E<sub>dep</sub>* of edges between nodes in the two graphs. Due to the dependencies defined by the set *E<sub>dep</sub>*, a node failure in one network may cause the failure of other nodes within the same network, as well as on the other network. Failure propagation models differ in how they assign interdependencies between networks and in how they define the conditions that a node must meet in order to be considered operational. Figure 1 summarizes the graphical notations adopted for nodes and links in this chapter.

<img src="http://s20.postimg.org/efpk6ge3h/legend_full.png" alt="Legend" width="530"/>

**Figure 1:** Graphical notation used for nodes and links in Figures

Existing models for failure propagation
---------------------------------------

In the following, we describe two existing models that we use for comparison with the our proposed model. The first model has been one of the first proposed in this context, in the pioneering work of Buldyrev et al. [here](http://www.nature.com/nature/journal/v464/n7291/full/nature08932.html) We refer to this model as the *Uniform model*. It is a relatively simple model, based on several simplifying assumptions. In contrast, the second model has been recently proposed [here](http://ieeexplore.ieee.org/xpl/articleDetails.jsp?reload=true&arnumber=6863675), and addresses more general scenarios and more complex failure propagation conditions. We refer to this model as the *Small Clusters* model.

### Uniform model

The Uniform model assumes that all nodes, in both the power and communications networks, are homogeneous in terms of their roles and in the failure propagation process. Because of its uniform construction and behavior, we refer to this model as the *Uniform model*.

**Interdependencies.** This model assumes the so called *one-to-one* dependency, that is, a node *u* in a network depends on exactly one node *v* in the other network, and, vice-versa, *v* depends only on *u*. To represent this, we consider the edges in *E<sub>dep</sub>* to be undirected, and the inter-degree of each node to be exactly one. Figure 2 shows the structure of the Uniform model.

<img src="http://s20.postimg.org/bhslcr6fx/Uniform_model_structure.png" alt="Structure of the Uniform model" width="270"/>

**Figure 2:** Structure of the Uniform model showing a 1-to-1 dependency

Both assumptions mentioned above considerably simplify the structure of real networks and their interdependencies. In fact, real networks are highly heterogeneous, and their interdependencies can be multiple, directed and asymmetrical.

**Failure propagation.** According to the Uniform model, a node *u* is considered *operational* if it belongs to the *giant component* of its network and if the node *v* on which it depends, i.e., *(u,v) ∈ E<sub>dep</sub>* is also operational.

Let *GC(G<sub>pow</sub>)* and *GC(G<sub>com</sub>)* be the set of currently operational nodes in the giant component of the power and communications network, respectively. Let us consider a node *u ∈ V<sub>pow</sub>* in the power network. This node fails if (i) *u ∉ GC(G<sub>pow</sub>)* (intra-network failure), and (ii) *∄ (u, v) ∈ E<sub>dep</sub>* s.t. *v ∈ GC(G<sub>com</sub>)* (inter-network failure). Similar conditions can be easily defined for nodes in the communications network.

Given the above failure propagation conditions, we provide in Algorithm Simulation the framework used to determine the failure propagation. We denote by *F<sup>0</sup>* the initial set of failed nodes at time *t=0*, and we assume for simplicity that nodes initially fail in the power network, i.e., we assume *F<sup>0</sup> ⊆ V<sub>pow</sub>*. A similar approach can be used to consider nodes initially failed in the communications network, or in both networks. Additionally, we denote by *F<sub>pow</sub><sup>t</sup>* and *V<sub>pow</sub><sup>t</sup>* the set of nodes that at round *t* are failed and operational, respectively. We use a similar notation, *F<sub>com</sub><sup>t</sup>* and *V<sub>com</sub><sup>t</sup>*, for the communications network.

![Uniform model simulation algorithm](http://s20.postimg.org/hdmj05lr1/Uniform_model_simulation_algorithm.png)

**Figure 3:** Algorithm to simulate cascading failures according to the Uniform model

Given the initial failed nodes, the failure conditions are checked in phases. In the first phase (lines 6-7), the algorithm checks the new intra-network failures in the power network, i.e., if there are nodes that no more belong to the giant component. In the second phase (lines 8-9), it checks if there are some additional inter-network failures, i.e., if some power nodes depend on failed communications nodes, and hence they also fail. The last two phases (lines 10-13) perform similar checks for nodes on the communications network. The algorithm iterates until the cascading failure effects converge and no more failures occur.

### Small clusters model

The Small Clusters (SC) model is more advanced and takes into account different roles of nodes in the communications network, more complex network interdependencies and failure propagation schemes. In particular, this model introduces two types of nodes in the communications network, *control nodes* and *relay nodes*. Control nodes are responsible for controlling the functionality of the nodes in the power grid, while relay nodes provide the communications infrastructure of the communications network. We refer to the set of control nodes as *V<sub>cc</sub>*, and to the set of relay nodes as *V<sub>rl</sub>*. Therefore, *V<sub>com</sub> = V<sub>cc</sub> ∪ V<sub>rl</sub>*. Figure 4 shows the structure of the SC model. Only the roles of nodes in the communications network are considered.

<img src="http://s20.postimg.org/dnmw799wd/Small_Clusters_model_structure.png" alt="Structure of the Small Clusters model" width="270"/>

**Figure 4:** Structure of the Uniform model showing a k-n dependency

**Interdependencies.** The model adopts an interdependency structure known as the *k-n* dependency, initially proposed [here](http://ieeexplore.ieee.org/xpl/articleDetails.jsp?arnumber=6558528). According to this model each node in *G<sub>pow</sub>* depends on *k* control nodes in *G<sub>com</sub>*, while every control node in *G<sub>com</sub>* supports *n* nodes in *G<sub>pow</sub>*. Additionally, every node in *G<sub>com</sub>* depends on *one* power node in *G<sub>pow</sub>* for power supply. Dependencies are directional and asymmetric, so if a node *u* depends on a node *v*, it does not imply that *v* depends on *u*.

Since dependencies are directional (arcs instead of edges), two different sets of dependency arcs are introduced, *A<sub>ctrl</sub> ⊆ V<sub>pow</sub> × V<sub>com</sub>* and *A<sub>energy</sub> ⊆ V<sub>com</sub> × V<sub>pow</sub>*, where *×* is the Cartesian product operation. An arc *(u,v) ∈ A<sub>ctrl</sub>* means that the power node *u* is controlled by the control center *v*. Similarly, an arc *(u,v) ∈ A<sub>energy</sub>* means that a communications node *u* is powered by a node *v* of the power network.

**Failure propagation.** The SC model is based on the observation that the giant component, as a criteria to determine if a node is functional, is not representative of the operation of real systems. The authors point out in that sufficiently large components can also be operational, although disconnected from the giant component. For this reason, the model introduces a threshold `Δ` on the size of a component, above which the nodes are considered to be able to operate. In addition, such nodes also need to have at least an interlink to the other network. As a result, some autonomous clusters can keep operating although they become disconnected from the giant component.

In the SC model, the propagation of failures across networks is determined using a scheme similar to the Uniform model. We do not provide the pseudo-code due to space limitations. However, it can be easily obtained from Algorithm Simulation by substituting the failure conditions of the Uniform model with those of the SC model.

The SC model significantly improves previous approaches, however it still overlooks several important aspects of real systems. In particular, all nodes in the power networks are considered homogeneous, while in real power system we observe nodes which produce energy, transfer energy, and distribute energy. In addition, the size of a component alone is not sufficient to determine its capability to operate. For instance, a group of substations will not be able to distribute any energy if it is not connected to any power plant. Finally, the SC model only considers logical dependencies of power nodes with the control center. It does not consider that such control can only be realized if the power nodes can access the communications network through a relay node to communicate with their control center. In the next section we introduce our realistic failure propagation model, which takes into account these aspects of real systems.

![Small Clusters model simulation algorithm](http://s20.postimg.org/uj2169fml/Small_Clusters_model_simulation_algorithm.png)

**Figure 5:** Algorithm to simulate cascading failures according to the Small Clusters model

HINT: Heterogeneous Interdependent NeTworks
-------------------------------------------

In this section we introduce HINT, our proposed model for realistic failure propagation in interdependent power and communications networks. Unlike the Uniform and SC models, HINT specifically addresses the heterogeneity of the structure of both networks, and differentiates between *logical* and *physical* interdependencies. Based on these features, we define a set of conditions to determine the spreading of intra- and inter-network failures.

**Network heterogeneity.** We consider nodes in the power grid *G<sub>pow</sub>* to be functionally separated in three categories: *generation* nodes *V<sub>gen</sub>*, *transmission* nodes *V<sub>ts</sub>*, and *distribution* nodes *V<sub>ds</sub>*. Generation nodes, such as power plants, produce electricity. Transmission nodes connect power lines and are used for switching current. Finally, distribution nodes are substations containing transformers that step down the voltage and distribute electricity to the final users. We do not address the customer level of the power grid, i.e. the part connecting distribution substations to customer buildings, since it has marginal effects on the failure propagation. Nevertheless, the model can be easily extended to also include such level.

Similarly, we differentiate nodes in the communications network *G<sub>com</sub>* considering control centers *V<sub>cc</sub>*, that remotely operate the power grid, and relay nodes *V<sub>rl</sub>* which are only responsible for data communication. Figure 6 shows the structure of HINT. The roles of all the represented nodes are taken into account by our model.

**Interdependencies.** HINT specifically considers *logical* and *physical* interdependencies between the power and the communications network. Physical dependencies occur between the nodes in the communications network and nodes in the power network. In particular, a node in the communications network has a physical dependency with the nodes in the power network from which it receives power. Differently from previous works, we impose that only distribution nodes can provide power to the communications nodes, as is the case in real systems. We represent such dependencies with the set of directional inter-arcs *A<sub>energy</sub>*.

Logical dependencies occur between nodes in the power network and control centers in the communications network. These dependencies represent the control that power nodes need to operate, and are represented by the set of arcs *A<sub>ctrl</sub>*.

Finally, we introduce a new kind of physical dependencies between power nodes and communications nodes. In fact, although a power node is controlled by a control center, this control is only possible if the power node can access the communications network. For this reason, in our model each node in the power network has a physical dependency with a relay node, which is used to access the communications network. We represent such dependencies with the set of directional inter-arcs *A<sub>info</sub>*. Note that the dependencies in *A<sub>ctrl</sub>* indicate the required logical information-exchange with the control center, while the dependencies in *A<sub>info</sub>* refer to actual links used to exchange such information.

<img src="http://s20.postimg.org/fth71rdct/HINT_model_structure.png" alt="Structure of the HINT model" width="270"/>

**Figure 6:** Structure of the Uniform model showing a realistic dependency

**Failure propagation.** The failure propagation scheme in HINT takes into account the heterogeneity of nodes as well as the physical and logical dependencies described above. In the following, we denote by *op(u)* the fact that node *u* is currently operational, and by *¬ op(u)* otherwise. Additionally, given two nodes, *u* and *v*, in the same network, we introduce the function *path(u, v)*. This function returns a set of nodes that are currently operational and constitute a path from *u* to *v* in their network, if it exists, and *Ø* otherwise.

We consider a node *u* in the communications network to *fail* only if none of the distribution substations it draws power from is operative. That is, *u* fails if *∀ v* s.t. *(u, v) ∈ A<sub>info</sub>*, *¬ op(u)*. Note that, as in real systems, in our model the functionality of a node in the communications network does not depend on the size of the component it belongs to, as long as it receives power.

According to HINT, a node *v* in the power grid may fail for several reasons. Node *v* fails if all the control centers that are responsible for its operation have failed, that is *∀ u* s.t. *(v, u) ∈ A<sub>ctrl</sub>*, *¬ op(u)*. Additionally, although some control centers may be operational after the failure, such control cannot be performed if *v* cannot access the communications network because the relay nodes it uses for this purpose have failed. For this reason we also introduce the following condition, *v* fails if *∀ u* s.t. *(v, u) ∈ A<sub>info</sub>*, *¬ op(u)*.

The access to the communications network is necessary but not sufficient to ensure the operation of *v*. In fact, for a control center to be able to properly control *v*, there must be connectivity between the control center and at least a relay node that *v* uses to access the communications network. Formally, *v* fails if *∀ u,q* s.t. *(v, u) ∈ A<sub>info</sub>* and *(v, q) ∈ A<sub>ctrl</sub>*, *path(u, q) = Ø*.

Finally, a node *v* in the transmission and distribution network can be operational only if it receives power from a generator. We model this by allowing *v* to be functional only if there exists at least a path in the power network that connects *v* to a generator which is currently operational. In other words, a distribution or transmission node *v* fails if *∀ q ∈ V<sub>gen</sub>* s.t. *op(q)*, *path(v, q) = Ø*.

![HINT model simulation algorithm](http://s20.postimg.org/n5mn7avkt/HINT_model_simulation_algorithm.png)

**Figure 7:** Algorithm to simulate cascading failures according to the HINT model
