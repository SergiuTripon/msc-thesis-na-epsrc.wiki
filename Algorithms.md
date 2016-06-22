> [Home](https://github.com/SergiuTripon/msc-thesis-na-epsrc/wiki/) ▸ Algorithms

---

### Contents

* **[Infomap (INP by Rosvall and Bergstrom)](#user-content-infomap-inp-by-rosvall-and-bergstrom)**
* **[Walktrap (WT by Pons and Latapy)](#user-content-walktrap-wt-by-pons-and-latapy)**
* **[Spinglass (SG by Reichardt and Bornholdt)](#user-content-spinglass-sg-by-reichardt-and-bornholdt)**
* **[Louvain (LV by Blondel et al.)](#user-content-louvain-lv-by-blondel-et-al)**
* **[Commfind (CF by Donetti and Muñoz)](#user-content-commfind-cf-by-donetti-and-muñoz)**

---

### Infomap (INP by Rosvall and Bergstrom)

The community structure is represented through a two-level nomenclature based on Huffman coding:
* one to distinguish communities in the network;
* the other to distinguish nodes in a community;

The problem of finding the best partition is expressed as minimizing the quantity of information needed to represent some random walk in the network using this nomenclature. With a partition containing few inter community links, the walker will probably stay longer inside communities, therefore only the second level will be needed to describe its path, leading to a compact representation.

The authors optimize their criterion using simulated annealing.

---

### Walktrap (WT by Pons and Latapy)

Walktrap uses a hierarchical agglomerative method like FastGreedy (FG) but with a different merging criterion. Unlike FG, which relies on the modularity measure, WT uses a node-to-node distance measure to identify the closest communities.

This distance is based on the concept of random-walk. If two nodes are in the same community, the probability to get to a third one located in the same community through a random walk should not be very different for both of them. The distance is constructed by summing these differences over all nodes, with a correction for degree.

---

### Spinglass (SG by Reichardt and Bornholdt)

Spinglass relies on an analogy between a very popular statistical mechanic model called Potts spin glass, and the community structure.

It applies the simulated annealing optimization technique on this model to optimize the modularity.

---

### Louvain (LV by Blondel et al.)

Louvain is another optimization algorithm proposed by Blondel et al. It is an improvement of FG, introducing a two-phase hierarchical agglomerative approach.

During the first phase, the algorithm applies a greedy optimization to identify the communities. During the second phase, it builds a new network whose nodes are the communities found during the first phase.

The intra-community links are represented by self-loops, whereas the inter-community links are aggregated and represented as links between the new nodes.

The process is repeated on this new network, and stops when only one community remains.

---

### Commfind (CF by Donetti and Muñoz)

It combines the analysis of the Laplacian matrix eigenvectors used in classic graph partitioning with a cluster analysis step. Instead of using the best eigenvector to iteratively perform bisections of the network, it takes advantage of the  best ones. Communities are obtained by a cluster analysis of the projected nodes in this dimensional space.

---