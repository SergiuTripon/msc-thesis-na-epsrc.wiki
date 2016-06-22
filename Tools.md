> [Home](https://github.com/SergiuTripon/msc-thesis-na-epsrc/wiki/) ▸ Tools

---

### Contents

* **[IDEs](user-content-ides)**
    * [JetBrains PyCharm](#user-content-jetbrains-pycharm)
* **[Spreadsheet](#user-content-spreadsheet)**
    * [Microsoft Excel](#user-content-microsoft-excel)
* **[Analysis and Visualisation](#user-content-analysis-and-visualisation)**
    * [iGraph](#user-content-igraph)
    * [NetworkX](#user-content-networkx)
    * [Stanford SNAP](#user-content-stanford-snap)
    * [Gephi](#user-content-gephi)
    * [Graphistry](#user-content-graphistry)

---

### IDEs

#### [JetBrains PyCharm](https://www.jetbrains.com/pycharm/)

* develop web-scraper
* integrate analysis and visualisation tools

<div align="right"><a href="#user-content-contents">Go to top</a></div>

---

### Spreadsheet

#### [Microsoft Excel](https://products.office.com/en-gb/excel)

* performing statistical analysis on the data

<div align="right"><a href="#user-content-contents">Go to top</a></div>

---

### Analysis and Visualisation

#### [iGraph](http://igraph.org/python/")

* 10 functions related to communities
* analysing the networks
* visualising the networks
* applying community detection algorithms to the networks

##### Functions related to communities

* **[community_fastgreedy](http://igraph.org/python/doc/igraph.Graph-class.html#community_fastgreedy)**

    **Description**

    Community structure based on the greedy optimization of modularity.

    This algorithm merges individual nodes into communities in a way that greedily maximizes the modularity score of the graph. It can be proven that if no merge can increase the current modularity score, the algorithm can be stopped since no further increase can be achieved.

    This algorithm is said to run almost in linear time on sparse graphs.

    **Reference**

    * A Clauset, MEJ Newman and C Moore: Finding community structure in very large networks. Phys Rev E 70, 066111 (2004).

* **[community_infomap](http://igraph.org/python/doc/igraph.Graph-class.html#community_infomap)**

    **Description**

    Finds the community structure of the network according to the Infomap method of Martin Rosvall and Carl T. Bergstrom.

    **References**

    * M. Rosvall and C. T. Bergstrom: Maps of information flow reveal community structure in complex networks, PNAS 105, 1118 (2008). [http://dx.doi.org/10.1073/pnas.0706851105](http://dx.doi.org/10.1073/pnas.0706851105), [http://arxiv.org/abs/0707.0609](http://arxiv.org/abs/0707.0609);
    * M. Rosvall, D. Axelsson, and C. T. Bergstrom: The map equation, Eur. Phys. J. Special Topics 178, 13 (2009). [http://dx.doi.org/10.1140/epjst/e2010-01179-1](http://dx.doi.org/10.1140/epjst/e2010-01179-1), [http://arxiv.org/abs/0906.1405](http://arxiv.org/abs/0906.1405);

* **[community_leading_eigenvector_naive](http://igraph.org/python/doc/igraph.Graph-class.html#community_leading_eigenvector_naive)**

    **Description**

    A naive implementation of Newman's eigenvector community structure detection.

    This function splits the network into two components according to the leading eigenvector of the modularity matrix and then recursively takes the given number of steps by splitting the communities as individual networks. 

    This is not the correct way, however, see the reference for explanation. Consider using the correct **community_leading_eigenvector** method instead.

    **Reference**

    * MEJ Newman: Finding community structure in networks using the eigenvectors of matrices, arXiv:physics/0605087

* **[community_leading_eigenvector](http://igraph.org/python/doc/igraph.Graph-class.html#community_leading_eigenvector)**

    **Description**

    Newman's leading eigenvector method for detecting community structure. This is the proper implementation of the recursive, divisive algorithm: each split is done by maximizing the modularity regarding the original network.

    **Reference**

    * MEJ Newman: Finding community structure in networks using the eigenvectors of matrices, arXiv:physics/0605087

* **[community_label_propagation](http://igraph.org/python/doc/igraph.Graph-class.html#community_label_propagation)**

    **Description**

    Finds the community structure of the graph according to the label propagation method of Raghavan et al.

    Initially, each vertex is assigned a different label. After that, each vertex chooses the dominant label in its neighbourhood in each iteration. Ties are broken randomly and the order in which the vertices are updated is randomized before every iteration. The algorithm ends when vertices reach a consensus. Note that since ties are broken randomly, there is no guarantee that the algorithm returns the same community structure after each run. In fact, they frequently differ.

    See the paper of Raghavan et al on how to come up with an aggregated community structure.

    **Reference**

    * Raghavan, U.N. and Albert, R. and Kumara, S. Near linear time algorithm to detect community structures in large-scale networks. Phys Rev E 76:036106, 2007. [http://arxiv.org/abs/0709.2938](http://arxiv.org/abs/0709.2938).

* **[community_multilevel](http://igraph.org/python/doc/igraph.Graph-class.html#community_multilevel)**

    **Description**

    Community structure based on the multilevel algorithm of Blondel et al.

    This is a bottom-up algorithm: initially every vertex belongs to a separate community, and vertices are moved between communities iteratively in a way that maximizes the vertices' local contribution to the overall modularity score. When a consensus is reached (i.e. no single move would increase the modularity score), every community in the original graph is shrank to a single vertex (while keeping the total weight of the adjacent edges) and the process continues on the next level. The algorithm stops when it is not possible to increase the modularity any more after shrinking the communities to vertices.

    This algorithm is said to run almost in linear time on sparse graphs.

    **Reference**

    * VD Blondel, J-L Guillaume, R Lambiotte and E Lefebvre: Fast unfolding of community hierarchies in large networks, J Stat Mech P10008 (2008), [http://arxiv.org/abs/0803.0476](http://arxiv.org/abs/0803.0476)

* **[community_optimal_modularity](http://igraph.org/python/doc/igraph.Graph-class.html#community_optimal_modularity)**

    **Description**

    Calculates the optimal modularity score of the graph and the corresponding community structure.

    This function uses the GNU Linear Programming Kit to solve a large integer optimization problem in order to find the optimal modularity score and the corresponding community structure, therefore it is unlikely to work for graphs larger than a few (less than a hundred) vertices. Consider using one of the heuristic approaches instead if you have such a large graph.

* **[community_edge_betweenness](http://igraph.org/python/doc/igraph.Graph-class.html#community_edge_betweenness)**

    **Description**

    Community structure based on the betweenness of the edges in the network.

    The idea is that the betweenness of the edges connecting two communities is typically high, as many of the shortest paths between nodes in separate communities go through them. So we gradually remove the edge with the highest betweenness and recalculate the betweennesses after every removal. This way sooner or later the network falls of to separate components. The result of the clustering will be represented by a dendrogram.

* **[community_spinglass](http://igraph.org/python/doc/igraph.Graph-class.html#community_spinglass)**

    **Description**

    Finds the community structure of the graph according to the spinglass community detection method of Reichardt & Bornholdt.

    **References**

    * Reichardt J and Bornholdt S: Statistical mechanics of community detection. Phys Rev E 74:016110 (2006). [http://arxiv.org/abs/cond-mat/0603718](http://arxiv.org/abs/cond-mat/0603718).
* Traag VA and Bruggeman J: Community detection in networks with positive and negative links. Phys Rev E 80:036115 (2009). [http://arxiv.org/abs/0811.2329](http://arxiv.org/abs/0811.2329).

* **[community_walktrap](http://igraph.org/python/doc/igraph.Graph-class.html#community_walktrap)**

    **Description**

    Community detection algorithm of Latapy & Pons, based on random walks.

    The basic idea of the algorithm is that short random walks tend to stay in the same community. The result of the clustering will be represented as a dendrogram.

    **Reference**

    * Pascal Pons, Matthieu Latapy: Computing communities in large networks using random walks, http://arxiv.org/abs/physics/0512106.

<div align="right"><a href="#user-content-contents">Go to top</a></div>

#### [NetworkX](https://github.com/networkx/networkx)

* 6 functions related to communities
* analysing the networks
* visualising the networks
* applying community detection algorithms to the networks

##### Functions related to communities

* **[kernighan_lin_bisection](http://networkx.readthedocs.io/en/latest/reference/generated/networkx.algorithms.community.kernighan_lin.kernighan_lin_bisection.html#networkx.algorithms.community.kernighan_lin.kernighan_lin_bisection)**

    **Description**

    Partition a graph into two blocks using the Kernighan–Lin algorithm.

    This algorithm paritions a network into two sets by iteratively swapping pairs of nodes to reduce the edge cut between the two sets.

    **Reference**

    * Kernighan, B. W.; Lin, Shen (1970). “An efficient heuristic procedure for partitioning graphs.” Bell Systems Technical Journal 49: 291–307. Oxford University Press 2011.

* **[k_clique_communities](http://networkx.readthedocs.io/en/latest/reference/generated/networkx.algorithms.community.kclique.k_clique_communities.html#networkx.algorithms.community.kclique.k_clique_communities)**

    **Description**

    Find k-clique communities in graph using the percolation method.

    A k-clique community is the union of all cliques of size k that can be reached through adjacent (sharing k-1 nodes) k-cliques.

    **Reference**

    * Gergely Palla, Imre Derényi, Illés Farkas1, and Tamás Vicsek, Uncovering the overlapping community structure of complex networks in nature and society Nature 435, 814-818, 2005, doi:10.1038/nature03607

* **[asyn_lpa_communities](http://networkx.readthedocs.io/en/latest/reference/generated/networkx.algorithms.community.asyn_lpa.asyn_lpa_communities.html#networkx.algorithms.community.asyn_lpa.asyn_lpa_communities)**

    **Description**

    Returns communities in G as detected by asynchronous label propagation.

    The asynchronous label propagation algorithm is described in the reference. The algorithm is probabilistic and the found communities may vary on different executions.

    The algorithm proceeds as follows. After initializing each node with a unique label, the algorithm repeatedly sets the label of a node to be the label that appears most frequently among that nodes neighbors. The algorithm halts when each node has the label that appears most frequently among its neighbors. The algorithm is asynchronous because each node is updated without waiting for updates on the remaining nodes.

    This generalized version of the algorithm in [1] accepts edge weights.

    **Reference**

    * Raghavan, Usha Nandini, Réka Albert, and Soundar Kumara. “Near linear time algorithm to detect community structures in large-scale networks.” Physical Review E 76.3 (2007): 036106.

* **[coverage](http://networkx.readthedocs.io/en/latest/reference/generated/networkx.algorithms.community.quality.coverage.html#networkx.algorithms.community.quality.coverage)**

    **Description**

    Returns the coverage of a partition.

    The coverage of a partition is the ratio of the number of intra-community edges to the total number of edges in the graph.

    **Reference**

    * Santo Fortunato. “Community Detection in Graphs”. Physical Reports, Volume 486, Issue 3–5 pp. 75–174 [http://arxiv.org/abs/0906.0612](http://arxiv.org/abs/0906.0612)

* **[performance](http://networkx.readthedocs.io/en/latest/reference/generated/networkx.algorithms.community.quality.performance.html#networkx.algorithms.community.quality.performance)**

    **Description**

    Returns the performance of a partition.

    The performance of a partition is the ratio of the number of intra-community edges plus inter-community non-edges with the total number of potential edges.

    **Reference**

    * Santo Fortunato. “Community Detection in Graphs”. Physical Reports, Volume 486, Issue 3–5 pp. 75–174 [http://arxiv.org/abs/0906.0612](http://arxiv.org/abs/0906.0612)

* **[girvan_newman](http://networkx.readthedocs.io/en/latest/reference/generated/networkx.algorithms.community.centrality.girvan_newman.html#networkx.algorithms.community.centrality.girvan_newman)**

    **Description**

    Finds communities in a graph using the Girvan–Newman method.

<div align="right"><a href="#user-content-contents">Go to top</a></div>

#### [Stanford SNAP](https://github.com/snap-stanford/snap-python)

* 4 functions related to communities
* analysing the networks
* visualising the networks
* applying community detection algorithms to the networks

##### Functions related to communities

* **[CommunityCNM](http://snap.stanford.edu/snappy/doc/reference/CommunityCNM.html)**

    **Description**

    Uses the Clauset-Newman-Moore community detection method for large networks. At every step of the algorithm two communities that contribute maximum positive value to global modularity are merged. Fills CmtyV with all the communities detected and returns the modularity of the network.

* **[CommunityGirvanNewman](http://snap.stanford.edu/snappy/doc/reference/CommunityGirvanNewman.html)**

    **Description**

    Uses the Girvan-Newman community detection algorithm based on betweenness centrality on Graph. Fills CmtyV with all the communities detected and returns the modularity of the network.

* **[GetEdgesInOut](http://snap.stanford.edu/snappy/doc/reference/GetEdgesInOut.html)**

    **Description**

    Returns the number of reciprocal edges between the nodes in NIdV and the number of edges between the nodes in NIdV and the rest of the graph.

* **[GetModularity](http://snap.stanford.edu/snappy/doc/reference/GetModularity.html)**

    **Description**

    Computes the modularity score of a set of node ids NIdV in Graph. The function runs much faster if the number of edges in Graph is provided in the optional GEdges parameter.

<div align="right"><a href="#user-content-contents">Go to top</a></div>

#### [Gephi](https://github.com/gephi/gephi)

* visualising networks quickly
* exporting network in various formats

<div align="right"><a href="#user-content-contents">Go to top</a></div>

#### [Graphistry](https://github.com/graphistry/pygraphistry)

* visualising networks quickly
* performing basic analysis on the networks
* visualising the networks
* loading and visualising extremely large networks

<div align="right"><a href="#user-content-contents">Go to top</a></div>