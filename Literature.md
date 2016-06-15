###Contents

* **[Overview](https://github.com/SergiuTripon/msc-thesis-na-epsrc/wiki/Literature#user-content-overview)**
    * [Properties](https://github.com/SergiuTripon/msc-thesis-na-epsrc/wiki/Literature#user-content-properties)
    * [Applications](https://github.com/SergiuTripon/msc-thesis-na-epsrc/wiki/Literature#user-content-applications)
    * [Algorithms for finding communities](https://github.com/SergiuTripon/msc-thesis-na-epsrc/wiki/Literature#user-content-algorithms-for-finding-communities)
    * [Testing methods of finding communities algorithms](https://github.com/SergiuTripon/msc-thesis-na-epsrc/wiki/Literature#user-content-testing-methods-of-finding-communities-algorithms)
* **[Community Detection and Mining in Social Media Class](https://github.com/SergiuTripon/msc-thesis-na-epsrc/wiki/Literature#user-content-community-detection-and-mining-in-social-media-class)**
    * [Community Structure](https://github.com/SergiuTripon/msc-thesis-na-epsrc/wiki/Literature#user-content-community-structure)
    * [Community Detection](https://github.com/SergiuTripon/msc-thesis-na-epsrc/wiki/Literature#user-content-community-detection)
    * [Community Detection Evaluation](https://github.com/SergiuTripon/msc-thesis-na-epsrc/wiki/Literature#user-content-community-detection-evaluation)
* **[Community Detection](https://github.com/SergiuTripon/msc-thesis-na-epsrc/wiki/Literature#user-content-community-detection-1)**
    * [Community structure in social and biological networks](https://github.com/SergiuTripon/msc-thesis-na-epsrc/wiki/Literature#user-content-community-structure-in-social-and-biological-networks)
        * [Detecting Community Structure](https://github.com/SergiuTripon/msc-thesis-na-epsrc/wiki/Literature#user-content-detecting-community-structure)
        * [Edge "Betweenness" and Community Structure](https://github.com/SergiuTripon/msc-thesis-na-epsrc/wiki/Literature#user-content-edge-betweenness-and-community-structure)
        * [Tests of the Method](https://github.com/SergiuTripon/msc-thesis-na-epsrc/wiki/Literature#user-content-tests-of-the-method)
        * [Applications](https://github.com/SergiuTripon/msc-thesis-na-epsrc/wiki/Literature#user-content-applications-1)
    * [Finding and evaluating community structure in networks](https://github.com/SergiuTripon/msc-thesis-na-epsrc/wiki/Literature#user-content-finding-and-evaluating-community-structure-in-networks)
    * [Topic-oriented community detection of rating-based social networks](https://github.com/SergiuTripon/msc-thesis-na-epsrc/wiki/Literature#user-content-topic-oriented-community-detection-of-rating-based-social-networks)
    * [Social Features of Online Networks: The Strength of Intermediary Ties in Online Social Media](https://github.com/SergiuTripon/msc-thesis-na-epsrc/wiki/Literature#user-content-social-features-of-online-networks-the-strength-of-intermediary-ties-in-online-social-media-not-sure-if-useful)

### Overview

A network is said to have **community structure** if the nodes of the network can be easily grouped into (potentially overlapping) sets of nodes such that each set of nodes is densely connected internally.

In the particular case of *non-overlapping* community finding, this implies that the network divides naturally into groups of nodes with dense connections internally and sparser connections between groups. But *overlapping* communities are also allowed.

The more general definition is based on the principle that pairs of nodes are more likely to be connected if they are both members of the same community(ies), and less likely to be connected if they do not share communities.

#### Properties

In the context of networks, community structure refers to the occurrence of groups of nodes in a network that are more densely connected internally than with the rest of the network. This inhomogeneity of connections suggests that the network has certain natural divisions within it.

Communities are often defined in terms of the partition of the set of vertices, that is each node is put into one and only one community. This is a useful simplification and most community detection methods find this type of community structure.

However, in some cases a better representation could be one where vertices are in more than one community. This might happen in a social network where each vertex represents a person, and the communities represent the different groups of friends: one community for family, another community for co-workers, one for friends in the same sports club, and so on.

Some networks may not have any meaningful community structure. Many basic network models, for example, such as the random graph and the Barabási-Albert model, do not display community structure.

#### Applications

Community structures are quite common in real networks. Social networks include community groups (the origin of the term, in fact) based on common location, interests, occupation, etc. Metabolic networks have communities based on functional groupings. **Citation networks form communities by research topic.**

#### Algorithms for finding communities

Finding communities within an arbitrary network can be a computationally difficult task. The number of communities, if any, within the network is typically unknown and the communities are often of unequal size and/or density. Despite these difficulties, however, several methods for community finding have been developed and employed with varying levels of success.

**[Minimum-cut method](https://en.wikipedia.org/wiki/Community_structure#Minimum-cut_method)**

* one of the oldest algorithms for dividing networks into parts;
* variants include ratio cut and normalized cut;
* used in load balancing for parallel computing in order to minimize communication between processor nodes
* divides the network into a predetermined number of parts, usually of approximately the same size, chosen such that the number of edges between groups is minimized;
* works well in many of the applications for which it was originally intended but is less than ideal for finding community structure in general networks since it will find communities regardless of whether they are implicit in the structure, and it will find only a fixed number of them;

**[Hierarchical clustering](https://en.wikipedia.org/wiki/Community_structure#Hierarchical_clustering)**

* a similarity measure is defined which quantifies some (usually topological) type of similarity between node pairs;
* commonly used measures include the cosine similarity, the Jaccard index, and the Hamming distance between rows of the adjacency matrix;
* similar nodes are grouped into communities according to this measure
* several common schemes for performing the grouping, the two simplest being single-linkage and complete linkage clustering;
* **single-linkage clustering**: two groups are considered separate communities if and only if all pairs of nodes in different groups have similarity lower than a given threshold;
* **complete linkage clustering**: all nodes within every group have similarity greater than a threshold;
* novel approach involves the use of various similarity or dissimilarity measures, combined through convex sums, which has greatly improved the performance of this kind of methodology;

**[Girvan–Newman algorithm](https://en.wikipedia.org/wiki/Community_structure#Girvan.E2.80.93Newman_algorithm)**

* identifies edges in a network that lie between communities and then removes them, leaving behind just the communities themselves;
* identification is performed by employing the graph-theoretic measure betweenness centrality, which assigns a number to each edge which is large if the edge lies "between" many pairs of nodes;
* returns results of reasonable quality and is popular because it has been implemented in a number of standard software packages;
* it also runs slowly, taking time O(*m<sup>2</sup>n*) on a network of *n* vertices and *m* edges, making it impractical for networks of more than a few thousand nodes;

**[Modularity maximization](https://en.wikipedia.org/wiki/Community_structure#Modularity_maximization)**

* uses the Modularity benefit function;
* modularity measures the quality of a particular division of a network into communities;
* detects communities by searching over possible divisions of a network for one or more that have particularly high modularity;
* exhaustive search over all possible divisions is usually intractable, practical algorithms are based on approximate optimization methods such as greedy algorithms, simulated annealing, or spectral optimization, with different approaches offering different balances between speed and accuracy;
* a popular modularity maximization approach is the Louvain method, which iteratively optimizes local communities until global modularity can no longer be improved given perturbations to the current community state;
* currently, the best modularity maximization algorithm (winner of the 10th DIMACS Implementation Challenge) is an iterative ensemble algorithm;
* usefulness of modularity optimization is questionable, as it has been shown that modularity optimization often fails to detect clusters smaller than some scale, depending on the size of the network (resolution limit);
* on the other hand the landscape of modularity values is characterized by a huge degeneracy of partitions with high modularity, close to the absolute maximum, which may be very different from each other;

**[Statistical inference](https://en.wikipedia.org/wiki/Community_structure#Statistical_inference)**

* attempts to fit a generative model to the network data, which encodes the community structure;
* overall advantage of this approach compared to the alternatives is its more principled nature, and the capacity to inherently address issues of statistical significance;
* most methods in the literature are based on the stochastic block model as well as variants including mixed membership, degree-correction and hierarchical structures;
* model selection can be performed using principled approaches such as minimum description length and Bayesian model selection;
* currently many algorithms exist to perform efficient inference of stochastic block models, including belief propagation and agglomerative Monte Carlo;
* differently from approaches which attempt to cluster the network given an ad-hoc quality function, this class of methods is based on generative models which not only serve as a description of the large-scale structure of the network, but also can be used to generalize the data, and predict the occurrence of missing or spurious links in the network;

**[Clique based methods](https://en.wikipedia.org/wiki/Community_structure#Clique_based_methods)**

* cliques are subgraphs in which every node is connected to every other node in the clique;
* as nodes can not be more tightly connected than this, it is not surprising that there are many approaches to community detection in networks based on the detection of cliques in a graph and the analysis of how these overlap;
* as a node can be a member of more than one clique, a node can be a member of more than one community in these methods giving an overlapping community structure;
* one approach is to find the maximal cliques, that is find the cliques which are not the subgraph of any other clique;
* the classic algorithm to find these is the Bron-Kerbosch algorithm;
* the overlap of these can be used to define communities in several ways;
* the simplest is to consider only maximal cliques bigger than a minimum size (number of nodes);
* the union of these cliques then defines a subgraph whose components (disconnected parts) then define communities;
* the alternative approach to is to use cliques of fixed size, *k*;
* the overlap of these can be used to define a type of k-regular hypergraph or a structure which is a generalisation of the line graph (the case when *k*=2) known as a **Clique graph**;

#### Testing methods of finding communities algorithms

The evaluation of algorithms, to detect which are better at detecting community structure, is still an open question. It must be based on analyses of networks of known structure.

**["Four Groups" test](https://en.wikipedia.org/wiki/Community_structure#Testing_methods_of_finding_communities_algorithms)**

* divides the network into four equally-sized groups (usually of 32 nodes each) and the probabilities of connection within and between groups varied to create more or less challenging structures for the detection algorithm;
* such benchmark graphs are a special case of the planted l-partition model of Condon and Karp, or more generally of "stochastic block models," a general class of random network models containing community structure;

**[LFR benchmark](https://en.wikipedia.org/wiki/Community_structure#Testing_methods_of_finding_communities_algorithms)**

* proposed by Lancichinetti et al.;
* allows for varying group sizes and nontrivial degree distributions;
* an extension of the "four groups" benchmark that includes heterogeneous distributions of node degree and community size, making it a more severe test of community detection methods;

**[Computer-generated benchmarks](https://en.wikipedia.org/wiki/Community_structure#Testing_methods_of_finding_communities_algorithms)**

* start with a network of well-defined communities;
* then, this structure is degraded by rewiring or removing links and it gets harder and harder for the algorithms to detect the original partition;
* at the end, the network reaches a point where it is essentially random;
* this kind of benchmark may be called "open";
* the performance on these benchmarks is evaluated by measures such as normalized mutual information or variation of information;
* they compare the solution obtained by an algorithm with the original community structure, evaluating the similarity of both partitions;

---

### Community Detection and Mining in Social Media Class

#### Community Structure

   A community (group, cluster, cohesive subgroups, modules) is a set of nodes between which the interactions are (relatively) frequent;
   * **Community**: People in a group interact with each other more frequently than those outside the group;
   * friends of a friend are likely to be friends as well;
   * measured by clustering coefficient, density of connection among one's friends;
   * **Applications**: Recommendation based networks, Network Compression, Visualization of a huge network;

#### Community Detection

Community Detection involves discovering groups in a network where individuals group memberships are not explicitly given.

Roughly, community detection methods can be divided into 4 categories (not exclusive):

* **Node-Centric Community** - each node is a group that satisfies certain properties;
    * cliques, k-cliques, k-clubs;
* **Group-Centric Community** - consider the connections within a group as a whole, the group has to satisfy certain properties without zooming into node-level;
    * quasi-cliques;
* **Network-Centric Community** - partition the whole network into several disjoint sets;
    * clustering based on vertex similarity;
    * latent space models, block models, spectral clustering, modularity maximization;
* **Hierarchy-Centric Community** - construct a hierarchical structure of communities;
    * divisive clustering;
    * agglomerative clustering;

#### Community Detection Evaluation

* **For groups with clear definitions**
    * e.g. cliques, k-cliques, k-clubs, quasi-cliques;
    * verify whether the extracted communities satisfy the definition;
* **For networks with ground truth information**
    * normalized mutual information;
    * accuracy of pairwise community memberships;
* **For networks with semantics**
    * networks come with semantic or attribute information of nodes or connections;
    * human subjects can verify whether the extracted communities are coherent;
    * evaluation is qualitative;
    * it is also intuitive and helps understand a community;
* **For networks without ground truth or semantic information**
    * this is the most common situation;
    * an option is to resort to cross-validation;
        * extract communities from a (training) network
        * evaluate the quality of the community structure on a network constructed from a different date or based of a related type of interaction;
    * quantitative evaluation functions;
        * modularity;
        * block model approximation error;

---

### Community Detection

#### Community structure in social and biological networks

Authors propose a method for detecting community structure and apply it to the study of a number of different social and biological networks.

The ability to detect community structure in a network could clearly have practical applications.

* communities in a social network might represent real social groupings, perhaps by interest or background;
* communities in a citation network might represent related papers on a single topic;
* communities in a metabolic network might represent cycles and other functional groupings;
* communities on the web might represent pages on related topics

##### Detecting Community Structure

* **Hierarchical clustering**
    * One first calculates a weight *W<sub>ij</sub>* for every pair *i*,*j* of vertices in the network, which represents in some sense how closely connected the vertices are;
    * Then, one takes the *n* vertices in the network, with no edges between them, and adds edges between pairs one by one in order of their weights, starting with the pair with the strongest weight and progressing to the weakest;
    * As edges are added, the resulting graph shows a nested set of increasingly large components (connected subsets of vertices), which are taken to be the communities;

##### Edge "Betweenness" and Community Structure

Instead of trying to construct a measure that tells us which edges are most central to communities, we focus instead on those edges that are least central, the edges that are most "between" communities.

Rather than constructing communities by adding the strongest edges to an initially empty vertex set, we construct them by progressively removing edges from the original graph.

* edge betweenness of an edge is defined as the number of shortest paths between pairs of vertices that run along it;
* if there is more than one shortest path between a pair of vertices, each path is given equal weight such that the total weight of all of the paths is unity;
* if a network contains communities or groups that are only loosely connected by a few intergroup edges, then all shortest paths between different communities must go along one of these few edges;
* thus, the edges connecting communities will have high edge betweenness;
* by removing these edges, we separate groups from one another and so reveal the underlying community structure of the graph;

The algorithm proposed for identifying communities is simply stated as follows:

1. Calculate the betweenness for all edges in the network;
2. Remove the edge with the highest betweenness;
3. Recalculate betweennesses for all edges affected by the removal;
4. Repeat from step 2 until no edges remain;

The algorithm proposed has been implemented as follows:

* uses the fast algorithm of Newman to calculate the betweennesses, which calculates betweenness for all *m* edges in a graph of *n* vertices in time O(*mn*);
* because this calculation has to be repeated once for the removal of each edge, the entire algorithm runs in worst-case time O(*m<sup>2</sup>n*);
* however, after the removal of each edge, we only have to recalculate the betweennesses of those edges that were affected by the removal, which is at most only those in the same component as the removed edge.
* this means that running time may be better than worst-case for networks with strong community structure (those that rapidly break up into separate components after the first few iterations of the algorithm);

To try to reduce the running time of the algorithm further, one might be tempted to calculate the betweennesses of all edges only once and then remove them in order of decreasing betweenness.

We find, however, that this strategy does not work well, because if two communities are connected by more than one edge, then there is no guarantee that all of those edges will have high betweenness-we only know that at least one of them will.

By recalculating betweennesses after the removal of each edge we ensure that at least one of the remaining edges between two communities will always have a high value.

##### Tests of the Method

The authors present a number of tests of the algorithm on computer-generated graphs and on real-world networks for which the community structure is already known. In each case, they find that the algorithm reliably detects the known structure.

* **Computer-Generated Graphs**
    * algorithm applied to a large set of artificial, computer-generated graphs;
    * each graph was constructed with 128 vertices divided into four communities of 32 vertices each;
    * edges were placed between vertex pairs independently at random, with probability P<sub>in</sub> for vertices belonging to the same community and P<sub>out</sub> for vertices in different
communities, with P<sub>out</sub> \< P<sub>in</sub>. The probabilities were chosen so as to keep the average degree *z* of a vertex equal to 16.

    The algorithm performs nearly perfectly when z<sub>out</sub> \< 6, classifying 90% or more of the vertices correctly. Only for z<sub>out</sub> \>= 6 does the fraction correctly classified start to fall off substantially. In other words, the algorithm performs very well almost to the point at which each vertex has as many intercommunity as intracommunity connections.

* **Zachary’s Karate Club Study**

    * 34 members of a karate club were observed over a period of 2 years;
    * during the course of the study, a disagreement developed between the administrator of the club and the club’s instructor;
    * this ultimately resulted in the instructor’s leaving and starting a new club, taking about a half of the original club’s members with him;
    * Zachary constructed a network of friendships between members of the club, using a variety of measures to estimate the strength of ties between individuals;
    * this test used a simple unweighted version of his network and the algorithm was applied to it in an attempt to identify the factions involved in the split of club;

    The most fundamental split in the network is the first one at the top of the tree, which divides the network into two groups of roughly equal size. This split corresponds almost perfectly with the actual division of the club members after the break-up, as revealed by which club they attended afterwards.

    Only one node, node 3, is classified incorrectly. In other words, the application of the algorithm to the empirically observed network of friendships is a good predictor of the subsequent social evolution of the group.

    For comparison we also have performed a traditional hierarchical clustering based on edge-independent paths for the karate club network. This method correctly identifies the core vertex sets {1,2,3} and {33,34} of the two communities, but otherwise there appears to be little correlation with the actual split of the club, indicating once again that this method is significantly more accurate and sensitive than the standard method.

* **College Football**

    * network is a representation of the schedule of Division I games for the 2000 season;
    * vertices in the graph represent teams (identified by their college names);
    * edges represent regular-season games between the two teams they connect;
    * network incorporates a known community structure;
    * the teams are divided into conferences containing around 8–12 teams each. Games are more frequent between members of the same conference than between members of different conferences, with teams playing an average of about seven intraconference games and four interconference games in the 2000 season;
    * interconference play is not uniformly distributed;
    * teams that are geographically close to one another but belong to different conferences are more likely to play one another than teams separated by large geographic distances.

    Applying the algorithm to this network, we find that it identifies the conference structure with a high degree of success.

    Almost all teams are correctly grouped with the other teams in their conference. There are a few independent teams that do not belong to any conference-these tend to be grouped with the conference with which they are most closely associated.

    The few cases in which the algorithm seems to fail actually correspond to nuances in the scheduling of games. For example, the Sunbelt Conference is broken into two pieces and grouped with members of the Western Athletic Conference. This happens because the Sunbelt teams played nearly as many games against Western Athletic teams as they did against teams in their own conference. They also played quite a large fraction of their interconference games against Mid-American teams.

    Naturally, our algorithm fails in cases like this where the network structure genuinely does not correspond to the conference structure. In all other respects, however, it performs remarkably well.

##### Applications

* **Collaboration Network**

    * the community-finding method applied to a collaboration network of scientists at the Santa Fe Institute, an interdisciplinary research center in Santa Fe, New Mexico;
    * 271 vertices in this network represent scientists in residence at the Santa Fe Institute during any part of calendar year 1999 or 2000 and their collaborators;
    * an edge is drawn between a pair of scientists if they coauthored one or more articles during the same time period;
    * the network includes all journal and book publications by the scientists involved, along with all papers that appeared in the institute’s technical reports series;
    * on average, each scientist coauthored articles with approximately five others;

    We find that the algorithm splits the network into a few strong communities, with the divisions running principally along disciplinary lines. The community indicated by diamonds is the least well defined and represents a group of scientists using agent-based models to study problems in economics and traffic flow. The algorithm further divides this group into smaller components that correspond roughly with the split between economics and traffic.

* **Food Web**

    * the algorithm was also applied to a food web of marine organisms living in the Chesapeake Bay, a large estuary on the east coast of the United States;
    * the network was originally compiled by Baird and Ulanowicz and contains 33 vertices representing the ecosystem’s most prominent taxa;
    * most taxa are represented at the species or genus level, although some vertices represent larger groups of related species;
    * edges between taxa indicate trophic relationships - one taxon feeding on another;
    * although relationships of this kind are inherently directed, we here ignore direction and consider the network to be undirected;

    Applying our algorithm to this network, we find two well defined communities of roughly equal size, plus a small number of vertices that belong to neither community.

    The split between the two large communities corresponds quite closely with the division between pelagic organisms (those that dwell principally near the surface or in the middle depths of the bay) and benthic organisms (those that dwell near the bottom).

    Interestingly, the algorithm includes within each group organisms from a variety of different trophic levels. This finding contrasts with other techniques that have been used to analyze food webs, which tend to cluster taxa according to trophic level rather than habitat. Our results seem to imply that pelagic and benthic organisms in the Chesapeake Bay can be separated into reasonably self-contained ecological subsystems.

    The separation is not perfect: a small number of benthic organisms find their way into the pelagic community, presumably indicating that these species play a substantial role in the food chains of their surface-dwelling colleagues. This finding suggests that the simple traditional division of taxa into pelagic or benthic may not be an ideal classification in this case.

#### Finding and evaluating community structure in networks

Similar to **Community structure in social and biological networks** above.

#### Topic-oriented community detection of rating-based social networks

The goal of this paper is to demonstrate the effect of topic consideration in finding more meaningful communities in social networking sites in which the users express their feelings toward different objects (like movies) by means of rating.

#####Topic-oriented community detection in a social network

* Preprocessing and annotating topic labels

    * people communicate with each other through social objects;
    * these objects often imply the topics which people are interested in;
    * social objects can be classified into two kinds of situations:
        * the social objects which are attached to multi-members
        * the social objects which are attached to one member

    In the first situation, the edges between members are built because of a social object. An example of this situation can be happened in a movie rating network. In this network, edges between members are built when they rate the same movie. As a matter of fact, in this network, each movie (social object) is attached to multi members. The members of the movie rating network are connected to each other due to the rating of the same movie.

    In the second situation, each social object is attached to only one member. Therefore the social objects are considered to be the attributes of members of the network. An example of this situation can be found in a paper citation network. In this network, papers (members) cite each other. Also, each paper contains a text content (the title of a paper) which is a social object and can be considered as the attribute of the corresponding paper.

    * topics of each social object in a data set are retrieved;
    * each social object is labelled by its corresponding topic;

* Clustering social objects
    * social objects in a network are partitioned into different clusters;
    * Each cluster represents a unique topic which is shared by its members;
    * Since the data sets which are used in this paper contain social objects with labelled topics, we manually partition these social objects into different clusters;

* Creating topical clusters
    * partition the members of the network into different topical clusters;
    * in the first step, each social object has been annotated with a topic label;
    * in this step, members are partitioned into different topical clusters considering the topic labels of the
social objects they are involved in;
    * thus in this step we find clusters in which every member has the same topic of interest;
    * therefore the total number of topical clusters is equal to the number of topics of interest in the network;
    * a user can be a member of several topical clusters, since it is common for a user to be interested in several topics;

* Applying a community detection algorithm to the topical clusters

    * this step aims to find communities in each of the topical clusters which were created in the previous step;
    * members in each topical cluster are connected to each other with different strengths;
    * based on the number of ratings on the same social objects, some members may have stronger connections, while some others may have weak or no connections;

    In order to perform this process, many community detection algorithms can be employed such as GN and so on. Newman proposes an important algorithm to partition network graphs of links and nodes into sub graphs. He also introduces a concept which is called modularity.

    Since Newman’s algorithm was very time-consuming, Blondel et al. (2008) suggest the modified version of the algorithm in order to make it faster, giving rise to what is known as the "Louvain method". This algorithm is a modularity maximization algorithm which iteratively optimizes the modularity in a local way and aggregates nodes of the same community (Wang et al., 2014). In this paper, the "Louvain method" has been applied in order to find topical communities.

#####Experiment and analysis

* Real life data sets and performance metric
    * used the publicly available data sets in our experiments which are Movielens 100k, Book-Crossing, CIAO, MovieTweetings and Movielens Latest;
    Zhao et al. (2012) introduced a performance evaluation metric which considers both topic and linkage structure.

* Experiments
    * purity has its maximum value in each of the five data sets.
    * the reason is that, the topical clusters created in each data set incorporate members which are interested in the same unique topics;

* Comparison

    In order to prove the superiority of the results of detecting communities with topic consideration, in this section, we compare the results of topic-oriented community detection, with the results of classical community detection in which no content analysis is performed.

    In the process of classical community detection approach, a community detection algorithm is applied to a network in which the weight of the edges represents the number of communications between relevant nodes. In this condition, no content analysis is done.

    Modularity and Purity has higher values in the topic-oriented framework, since the basic network is partitioned into topical clusters, and each identified community includes members who have the same topic of interest.

#### Social Features of Online Networks: The Strength of Intermediary Ties in Online Social Media

Uncertain whether this paper is useful or not.

---

### Comparison of Community Detection methods

#### Community detection algorithms: a comparative analysis

#### Empirical Comparison of Algorithms for Network Community Detection

#### Qualitative Comparison of Community Detection Algorithms

#### Community Detection in Networks using Graph Distance

#### A Comparative Study of Various Frameworks for Community Detection in Dynamic Social Network

#### A Comparison of Community Detection Algorithms on Artificial Networks