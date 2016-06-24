> [Home](https://github.com/SergiuTripon/msc-thesis-na-epsrc/wiki/) ▸ [Tools](https://github.com/SergiuTripon/msc-thesis-na-epsrc/wiki/Tools/) ▸ iGraph

---

## Contents

* **1. [Use](#user-content-1-use)**
* **2. [Functions related to communities](#user-content-2-functions-related-to-communities)**
    * **2.1 [community_fastgreedy](#user-content-21-community_fastgreedy)**
        * 2.1.1 [Description](#user-content-211-description)
        * 2.1.2 [References](#user-content-212-references)
    * **2.2 [community_infomap](#user-content-22-community_infomap)**
        * 2.2.1 [Description](#user-content-221-description)
        * 2.2.2 [References](#user-content-222-references)
    * **2.3 [community_leading_eigenvector_naive](#user-content-23-community_leading_eigenvector_naive)**
        * 2.3.1 [Description](#user-content-231-description)
        * 2.3.2 [References](#user-content-232-references)
    * **2.4 [community_leading_eigenvector](#user-content-24-community_leading_eigenvector)**
        * 2.4.1 [Description](#user-content-241-description)
        * 2.4.2 [References](#user-content-242-references)
    * **2.5 [community_label_propagation](#user-content-25-community_label_propagation)**
        * 2.5.1 [Description](#user-content-251-description)
        * 2.5.2 [References](#user-content-252-references)
    * **2.6 [community_multilevel](#user-content-26-community_multilevel)**
        * 2.6.1 [Description](#user-content-261-description)
        * 2.6.2 [References](#user-content-262-references)
    * **2.7 [community_optimal_modularity](#user-content-27-community_optimal_modularity)**
        * 2.7.1 [Description](#user-content-271-description)
    * **2.8 [community_edge_betweenness](#user-content-28-community_edge_betweenness)**
        * 2.8.1 [Description](#user-content-281-description)    
    * **2.9 [community_spinglass](#user-content-29-community_spinglass)**
        * 2.9.1 [Description](#user-content-291-description)
        * 2.9.2 [References](#user-content-292-references)
    * **2.10 [community_walktrap](#user-content-210-community_walktrap)**
        * 2.10.1 [Description](#user-content-2101-description)
        * 2.10.2 [References](#user-content-2102-references)

## 1. Use

* 10 functions related to communities
* analysing the networks
* visualising the networks
* applying community detection algorithms to the networks

## 2. Functions related to communities

### 2.1 [community_fastgreedy](http://igraph.org/python/doc/igraph.Graph-class.html#community_fastgreedy)

#### 2.1.1 Description

Community structure based on the greedy optimization of modularity.

This algorithm merges individual nodes into communities in a way that greedily maximizes the modularity score of the graph. It can be proven that if no merge can increase the current modularity score, the algorithm can be stopped since no further increase can be achieved.

This algorithm is said to run almost in linear time on sparse graphs.

#### 2.1.2 Reference

* A Clauset, MEJ Newman and C Moore: Finding community structure in very large networks. Phys Rev E 70, 066111 (2004).

[Back to Top](#top)

---

### 2.2 [community_infomap](http://igraph.org/python/doc/igraph.Graph-class.html#community_infomap)

#### 2.2.1 Description

Finds the community structure of the network according to the Infomap method of Martin Rosvall and Carl T. Bergstrom.

#### 2.2.2 References

* M. Rosvall and C. T. Bergstrom: Maps of information flow reveal community structure in complex networks, PNAS 105, 1118 (2008). [http://dx.doi.org/10.1073/pnas.0706851105](http://dx.doi.org/10.1073/pnas.0706851105), [http://arxiv.org/abs/0707.0609](http://arxiv.org/abs/0707.0609);
* M. Rosvall, D. Axelsson, and C. T. Bergstrom: The map equation, Eur. Phys. J. Special Topics 178, 13 (2009). [http://dx.doi.org/10.1140/epjst/e2010-01179-1](http://dx.doi.org/10.1140/epjst/e2010-01179-1), [http://arxiv.org/abs/0906.1405](http://arxiv.org/abs/0906.1405);

[Back to Top](#top)

---

### 2.3 [community_leading_eigenvector_naive](http://igraph.org/python/doc/igraph.Graph-class.html#community_leading_eigenvector_naive)

#### 2.3.1 Description

A naive implementation of Newman's eigenvector community structure detection.

This function splits the network into two components according to the leading eigenvector of the modularity matrix and then recursively takes the given number of steps by splitting the communities as individual networks. 

This is not the correct way, however, see the reference for explanation. Consider using the correct **community_leading_eigenvector** method instead.

#### 2.3.2 Reference

* MEJ Newman: Finding community structure in networks using the eigenvectors of matrices, arXiv:physics/0605087

[Back to Top](#top)

---

### 2.4 [community_leading_eigenvector](http://igraph.org/python/doc/igraph.Graph-class.html#community_leading_eigenvector)

#### 2.4.1 Description

Newman's leading eigenvector method for detecting community structure. This is the proper implementation of the recursive, divisive algorithm: each split is done by maximizing the modularity regarding the original network.

#### 2.4.2 Reference

* MEJ Newman: Finding community structure in networks using the eigenvectors of matrices, arXiv:physics/0605087

[Back to Top](#top)

---

### 2.5 [community_label_propagation](http://igraph.org/python/doc/igraph.Graph-class.html#community_label_propagation)

#### 2.5.1 Description

Finds the community structure of the graph according to the label propagation method of Raghavan et al.

Initially, each vertex is assigned a different label. After that, each vertex chooses the dominant label in its neighbourhood in each iteration. Ties are broken randomly and the order in which the vertices are updated is randomized before every iteration. The algorithm ends when vertices reach a consensus. Note that since ties are broken randomly, there is no guarantee that the algorithm returns the same community structure after each run. In fact, they frequently differ.

See the paper of Raghavan et al on how to come up with an aggregated community structure.

#### 2.5.2 Reference

* Raghavan, U.N. and Albert, R. and Kumara, S. Near linear time algorithm to detect community structures in large-scale networks. Phys Rev E 76:036106, 2007. [http://arxiv.org/abs/0709.2938](http://arxiv.org/abs/0709.2938).

[Back to Top](#top)

---

### 2.6 [community_multilevel](http://igraph.org/python/doc/igraph.Graph-class.html#community_multilevel)

#### 2.6.1 Description

Community structure based on the multilevel algorithm of Blondel et al.

This is a bottom-up algorithm: initially every vertex belongs to a separate community, and vertices are moved between communities iteratively in a way that maximizes the vertices' local contribution to the overall modularity score. When a consensus is reached (i.e. no single move would increase the modularity score), every community in the original graph is shrank to a single vertex (while keeping the total weight of the adjacent edges) and the process continues on the next level. The algorithm stops when it is not possible to increase the modularity any more after shrinking the communities to vertices.

This algorithm is said to run almost in linear time on sparse graphs.

#### 2.6.2 Reference

* VD Blondel, J-L Guillaume, R Lambiotte and E Lefebvre: Fast unfolding of community hierarchies in large networks, J Stat Mech P10008 (2008), [http://arxiv.org/abs/0803.0476](http://arxiv.org/abs/0803.0476)

[Back to Top](#top)

---

### 2.7 [community_optimal_modularity](http://igraph.org/python/doc/igraph.Graph-class.html#community_optimal_modularity)

#### 2.7.1 Description

Calculates the optimal modularity score of the graph and the corresponding community structure.

This function uses the GNU Linear Programming Kit to solve a large integer optimization problem in order to find the optimal modularity score and the corresponding community structure, therefore it is unlikely to work for graphs larger than a few (less than a hundred) vertices. Consider using one of the heuristic approaches instead if you have such a large graph.

[Back to Top](#top)

---

### 2.8 [community_edge_betweenness](http://igraph.org/python/doc/igraph.Graph-class.html#community_edge_betweenness)

#### 2.8.1 Description

Community structure based on the betweenness of the edges in the network.

The idea is that the betweenness of the edges connecting two communities is typically high, as many of the shortest paths between nodes in separate communities go through them. So we gradually remove the edge with the highest betweenness and recalculate the betweennesses after every removal. This way sooner or later the network falls of to separate components. The result of the clustering will be represented by a dendrogram.

[Back to Top](#top)

---

### 2.9 [community_spinglass](http://igraph.org/python/doc/igraph.Graph-class.html#community_spinglass)

#### 2.9.1 Description

Finds the community structure of the graph according to the spinglass community detection method of Reichardt & Bornholdt.

#### 2.9.2 References

* Reichardt J and Bornholdt S: Statistical mechanics of community detection. Phys Rev E 74:016110 (2006). [http://arxiv.org/abs/cond-mat/0603718](http://arxiv.org/abs/cond-mat/0603718).
* Traag VA and Bruggeman J: Community detection in networks with positive and negative links. Phys Rev E 80:036115 (2009). [http://arxiv.org/abs/0811.2329](http://arxiv.org/abs/0811.2329).

[Back to Top](#top)

---
### 2.10 [community_walktrap](http://igraph.org/python/doc/igraph.Graph-class.html#community_walktrap)

#### 2.10.1 Description

Community detection algorithm of Latapy & Pons, based on random walks.

The basic idea of the algorithm is that short random walks tend to stay in the same community. The result of the clustering will be represented as a dendrogram.

#### 2.10.2 Reference

* Pascal Pons, Matthieu Latapy: Computing communities in large networks using random walks, http://arxiv.org/abs/physics/0512106.

[Back to Top](#top)