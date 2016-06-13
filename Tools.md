
* **Gephi** | [https://gephi.org/](https://gephi.org/)
* **Graphistry** | [https://github.com/graphistry/pygraphistry](https://github.com/graphistry/pygraphistry)
* **NetworkX** | [https://github.com/networkx/networkx](https://github.com/networkx/networkx)
* **Stanford SNAP** | [https://github.com/snap-stanford/snap-python](https://github.com/snap-stanford/snap-python)
* **iGraph** | [http://igraph.org/python/](http://igraph.org/python/)

###iGraph

####[community_fastgreedy](http://igraph.org/python/doc/igraph.Graph-class.html#community_fastgreedy)

#####Description

Community structure based on the greedy optimization of modularity.

This algorithm merges individual nodes into communities in a way that greedily maximizes the modularity score of the graph. It can be proven that if no merge can increase the current modularity score, the algorithm can be stopped since no further increase can be achieved.

This algorithm is said to run almost in linear time on sparse graphs.

#####Reference

* A Clauset, MEJ Newman and C Moore: Finding community structure in very large networks. Phys Rev E 70, 066111 (2004).

---

####[community_infomap](http://igraph.org/python/doc/igraph.Graph-class.html#community_infomap)

#####Description

Finds the community structure of the network according to the Infomap method of Martin Rosvall and Carl T. Bergstrom.

#####References

* M. Rosvall and C. T. Bergstrom: Maps of information flow reveal community structure in complex networks, PNAS 105, 1118 (2008). [http://dx.doi.org/10.1073/pnas.0706851105](http://dx.doi.org/10.1073/pnas.0706851105), [http://arxiv.org/abs/0707.0609](http://arxiv.org/abs/0707.0609);
* M. Rosvall, D. Axelsson, and C. T. Bergstrom: The map equation, Eur. Phys. J. Special Topics 178, 13 (2009). [http://dx.doi.org/10.1140/epjst/e2010-01179-1](http://dx.doi.org/10.1140/epjst/e2010-01179-1), [http://arxiv.org/abs/0906.1405](http://arxiv.org/abs/0906.1405);

---

####[community_leading_eigenvector_naive](http://igraph.org/python/doc/igraph.Graph-class.html#community_leading_eigenvector_naive)

#####Description

A naive implementation of Newman's eigenvector community structure detection. This function splits the network into two components according to the leading eigenvector of the modularity matrix and then recursively takes the given number of steps by splitting the communities as individual networks. This is not the correct way, however, see the reference for explanation. Consider using the correct **community_leading_eigenvector** method instead.

#####Reference

* MEJ Newman: Finding community structure in networks using the eigenvectors of matrices, arXiv:physics/0605087

---

####[community_leading_eigenvector](http://igraph.org/python/doc/igraph.Graph-class.html#community_leading_eigenvector)

#####Description

Newman's leading eigenvector method for detecting community structure. This is the proper implementation of the recursive, divisive algorithm: each split is done by maximizing the modularity regarding the original network.

#####Reference

* MEJ Newman: Finding community structure in networks using the eigenvectors of matrices, arXiv:physics/0605087