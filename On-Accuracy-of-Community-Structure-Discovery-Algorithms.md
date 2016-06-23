> [Home](https://github.com/SergiuTripon/msc-thesis-na-epsrc/wiki/) ▸ [Literature Survey](https://github.com/SergiuTripon/msc-thesis-na-epsrc/wiki/Literature-Survey/) ▸ On Accuracy of Community Structure Discovery Algorithms

---

<div align="center"><b>Year</b>: 2011<br><b>Authors</b>: Günce Keziban Orman, Vincent Labatut, Hocine Cherifi</div>

---

## Contents

* **1. [Community Detection Algorithms](#user-content-community-detection-algorithms)**
    * 1.1 [Link-Centrality-Based Algorithms](#user-content-link-centrality-based-algorithms)
    * 1.2 [Modularity Optimization Algorithms](#user-content-modularity-optimization-algorithms)
    * 1.3 [Spectral Algorithms](#user-content-spectral-algorithms)
    * 1.4 [Random-Walk-Based Algorithms](#user-content-random-walk-based-algorithms)
    * 1.5 [Information-Based Algorithms](#user-content-information-based-algorithms)
    * 1.6 [Other Algorithms](#user-content-other-algorithms)
* **2. [Method](#user-content-method)**
    * 2.1 [Artificial Network Generation](#user-content-artificial-network-generation)
    * 2.2 [Performance Assessment](#user-content-performance-assessment)
* **3. [Results](#user-content-results)**

## Community Detection Algorithms

### Link-Centrality-Based Algorithms
* Radetal (Radicchi et al.)

[Back to Top](#top)

---

### Modularity Optimization Algorithms
* FastGreedy (FG) (Newman et al.)
* Louvain (LV) (Blondel et al.)
* Spinglass (SG) (Reichardt and Bornholdt)

[Back to Top](#top)

---

### Spectral Algorithms
* Leading Eigenvector (LEV) (Newman)
* Commfind (CF) (Donetti and Muñoz)

[Back to Top](#top)

---

### Random-Walk-Based Algorithms
* Walktrap (WT) (Pons and Latapy)
* MarkovCluster (MCL)

[Back to Top](#top)

---

### Information-Based Algorithms
* Infomod (IND) (Rosvall and Bergstorm)
* Infomap (INP) (Rosvall and Bergstorm)

[Back to Top](#top)

---

### Other Algorithms
* Label Propagation (LP) (Raghavan et al.)

[Back to Top](#top)

## Method

### Artificial Network Generation

* generated benchmark graph using the LFR benchmark;
    * nodes degrees and community sizes are both power-law distributed;

[Back to Top](#top)

---

### Performance Assessment

* as artificial networks are used, their communities are known a priori;
* uses NMI (Normalized mutual information) to compare algorithms;
    * NMI ranges from 0 to 1;
    * If the estimated communities correspond perfectly to the actual ones, the
measure takes the value 1;
    * It is zero when the estimated communities are independent from the actual
ones;
* for each combination of parameters, a sample containing 25 networks was produced;
* each of the eleven community detection algorithms presented are tested on all generated samples;
* their partitioning performance is assessed using NMI;
* to compare the algorithms, we average the measured NMI values over the 25 networks of each sample;
* to assess their influence, we calculate Pearson’s correlation between each parameter and the NMI values;

[Back to Top](#top)

## Results

* In all cases Infomap outperforms all the other algorithms under investigation. It succeeds in identifying the communities even for high mixing coefficient values.
* Walktrap, MarkovCluster, SpinGlass and Louvain also have an excellent performance level, although not as good.
* Leading Eigenvector and Commfind are clearly outclassed.
* Label Propagation exhibits very different results for sample networks generated with the same parameters values.
* The network size and the average degree are two other parameters which influence algorithms performance.
* When the network size increases, some algorithms (Infomap, Infomod, Louvain) perform better, some others perform worse (Commfind, SpinGlass, LeadingEigenvector, Louvain, Radetal) and for the rest of the algorithms (Walktrap, FastGreedy, MarkovCluster), the performances does not change.
* For all algorithms, the higher the degree, the better the performance.

[Back to Top](#top)