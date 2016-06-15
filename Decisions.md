### Contents

* **[Networks](#user-content-networks)**
    * [Main Networks](#user-content-main-networks)
        * [Community Detection in EPSRC's Research topic-based and area-based networks](#user-content-community-detection-in-epsrcs-research-topic-based-and-area-based-networks)
        * [Community Detection in EPSRC's researcher-based network](#user-content-community-detection-in-epsrcs-researcher-based-network)
    * [Other Potential Networks](#user-content-other-potential-networks)
        * [Community Detection in EPSRC's organisation-based network](#user-content-community-detection-in-epsrcs-organisation-based-network)
        * [Community Detection in EPSRC's region-based network](#user-content-community-detection-in-epsrcs-region-based-network)
* **[Community Detection Methods](#user-content-community-detection-methods)**
    * [Dynamic algorithm by Rosvall and Bergstrom (Infomap)](#user-content-dynamic-algorithm-by-rosvall-and-bergstrom-infomap)
    * [Algorithm of Girvan and Newman (GN)](#user-content-algorithm-of-girvan-and-newman-gn)
* **[Tools](#user-content-tools)**
    * [Analysis Tools](#user-content-analysis-tools)
        * [iGraph](#user-content-igraph)
        * [NetworkX](#user-content-networkx)
        * [Stanford SNAP](#user-content-stanford-snap)
    * [Visualisation Tools](#user-content-visualisation-tools)
        * [Gephi](#user-content-gephi)
        * [Graphistry](#user-content-graphistry)

---

### Networks

#### Main Networks

##### Community Detection in EPSRC's Research topic-based and area-based networks

EPSRC provides both its current research areas and research topics. The number of research topics is larger than the number of research areas. My understanding is that a significant number of research topics have to be to be covered by a few research areas. Currently, EPSRC's Grants on Web (GoW) lists 118 research areas and 223 research topics. Interestingly, there are 24 research areas and topics which share the same name.

By revealing and analysing the communities in the topic-based network, I believe that it would provide a better understanding of how one would proceed to categorise the topics within a research area.

* **create the research topic-based network**
    * apply several community detection algorithms to the created network
    * format the retrieved communities for analysis
    * plot retrieved communities for analysis
    * analyse community structure through both the obtained data and visualisation
* **create the research area-based network**
    * apply several community detection algorithms to the created network
    * format the retrieved communities for analysis
    * plot retrieved communities for analysis
    * analyse community structure through both the obtained data and visualisation
* **analyse the correlation between the research topic-based and area-based communities**

##### Community Detection in EPSRC's researcher-based network

The researcher-based network can be constructed in a number of ways:

* **grant-based**
    * extract researchers working on each grant;
    * draw an edge between researchers if they work/worked on a grant together;
    * the edge weight is represented by the number of grants two researchers work/worked on together;
* **topic-based**
    * extract researchers and their research topics;
    * draw an edge between researchers if they share the same research topic;
    * the edge weight is represented by the number of topics two research share;

#### Other Potential Networks

##### Community Detection in EPSRC's organisation-based network
##### Community Detection in EPSRC's region-based network

---

### Community detection methods

#### Dynamic algorithm by Rosvall and Bergstrom (Infomap)

#### Algorithm of Girvan and Newman (GN)

---

### Tools

#### Analysis Tools

##### iGraph
##### NetworkX
##### Stanford SNAP

#### Visualisation Tools

##### Gephi
##### Graphistry