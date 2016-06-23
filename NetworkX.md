> [Home](https://github.com/SergiuTripon/msc-thesis-na-epsrc/wiki/) ▸ [Tools](https://github.com/SergiuTripon/msc-thesis-na-epsrc/wiki/Tools/) ▸ NetworkX

---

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