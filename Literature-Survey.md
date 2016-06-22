> [Home](https://github.com/SergiuTripon/msc-thesis-na-epsrc/wiki/) ▸ Literature Survey

---

###Contents

* **[Overview](#user-content-overview)**
    * [Properties](#user-content-properties)
    * [Applications](#user-content-applications)
    * [Algorithms for finding communities](#user-content-algorithms-for-finding-communities)
    * [Testing methods of finding communities algorithms](#user-content-testing-methods-of-finding-communities-algorithms)
* **[Community Detection and Mining in Social Media Class](#user-content-community-detection-and-mining-in-social-media-class)**
    * [Community Structure](#user-content-community-structure)
    * [Community Detection](#user-content-community-detection)
    * [Community Detection Evaluation](#user-content-community-detection-evaluation)
* **[Community Detection](#user-content-community-detection-1)**
    * [Community structure in social and biological networks](#user-content-community-structure-in-social-and-biological-networks)
        * [Detecting Community Structure](#user-content-detecting-community-structure)
        * [Edge "Betweenness" and Community Structure](#user-content-edge-betweenness-and-community-structure)
        * [Tests of the Method](#user-content-tests-of-the-method)
        * [Applications](#user-content-applications-1)
    * [Finding and evaluating community structure in networks](#user-content-finding-and-evaluating-community-structure-in-networks)
    * [Topic-oriented community detection of rating-based social networks](#user-content-topic-oriented-community-detection-of-rating-based-social-networks)
        * [Topic-oriented community detection in a social network](#user-content-topic-oriented-community-detection-in-a-social-network)
        * [Experiment and analysis](#user-content-experiment-and-analysis)
* **[Community Detection Projects](#user-content-community-detection-projects)**
    * [Analysis of citation networks](#user-content-analysis-of-citation-networks)
        * [Introduction](#user-content-introduction)
        * [Data collection and network construction](#user-content-data-collection-and-network-construction)
        * [Community detection and naming the communities](#user-content-community-detection-and-naming-the-communities)
        * [Results](#user-content-results)
        * [Conclusion](#user-content-conclusion)
* **[Comparison of Community Detection methods](#user-content-comparison-of-community-detection-methods)**
    * [Community detection algorithms: a comparative analysis](#user-content-community-detection-algorithms-a-comparative-analysis)
        * [GN (Girvan and Newman) benchmark](#user-content-gn-girvan-and-newman-benchmark)
        * [LFR benchmark](#user-content-lfr-benchmark)
        * [The Algorithms](#user-content-the-algorithms)
        * [Tests on the GN benchmark](#user-content-tests-on-the-gn-benchmark)
        * [Tests on the LFR benchmark](#user-content-tests-on-the-lfr-benchmark)
        * [Summary](#user-content-summary)
    * [On Accuracy of Community Structure Discovery Algorithms](#user-content-on-accuracy-of-community-structure-discovery-algorithms)
        * [Community Detection Algorithms](#user-content-community-detection-algorithms)
        * [Method](#user-content-method)
        * [Results](#user-content-results-1)

---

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

* **Year**: 2002
* **Authors**: M. Girvan, M. E. J. Newman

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

* **Year**: 2003
* **Authors**: M. E. J. Newman, M. Girvan

Similar to **Community structure in social and biological networks** above.

[Go to top](#user-content-contents)

#### Topic-oriented community detection of rating-based social networks

* **Year**: 2015
* **Authors**: Ali Reihanian, Behrouz Minaei-Bidgoli, Hosein Alizadeh

The goal of this paper is to demonstrate the effect of topic consideration in finding more meaningful communities in social networking sites in which the users express their feelings toward different objects (like movies) by means of rating.

#####Topic-oriented community detection in a social network

* **Preprocessing and annotating topic labels**

    * people communicate with each other through social objects;
    * these objects often imply the topics which people are interested in;
    * social objects can be classified into two kinds of situations:
        * the social objects which are attached to multi-members
        * the social objects which are attached to one member

    In the first situation, the edges between members are built because of a social object. An example of this situation can be happened in a movie rating network. In this network, edges between members are built when they rate the same movie. As a matter of fact, in this network, each movie (social object) is attached to multi members. The members of the movie rating network are connected to each other due to the rating of the same movie.

    In the second situation, each social object is attached to only one member. Therefore the social objects are considered to be the attributes of members of the network. An example of this situation can be found in a paper citation network. In this network, papers (members) cite each other. Also, each paper contains a text content (the title of a paper) which is a social object and can be considered as the attribute of the corresponding paper.

    * topics of each social object in a data set are retrieved;
    * each social object is labelled by its corresponding topic;

* **Clustering social objects**
    * social objects in a network are partitioned into different clusters;
    * Each cluster represents a unique topic which is shared by its members;
    * Since the data sets which are used in this paper contain social objects with labelled topics, we manually partition these social objects into different clusters;

* **Creating topical clusters**
    * partition the members of the network into different topical clusters;
    * in the first step, each social object has been annotated with a topic label;
    * in this step, members are partitioned into different topical clusters considering the topic labels of the
social objects they are involved in;
    * thus in this step we find clusters in which every member has the same topic of interest;
    * therefore the total number of topical clusters is equal to the number of topics of interest in the network;
    * a user can be a member of several topical clusters, since it is common for a user to be interested in several topics;

* **Applying a community detection algorithm to the topical clusters**

    * this step aims to find communities in each of the topical clusters which were created in the previous step;
    * members in each topical cluster are connected to each other with different strengths;
    * based on the number of ratings on the same social objects, some members may have stronger connections, while some others may have weak or no connections;

    In order to perform this process, many community detection algorithms can be employed such as GN and so on. Newman proposes an important algorithm to partition network graphs of links and nodes into sub graphs. He also introduces a concept which is called modularity.

    Since Newman’s algorithm was very time-consuming, Blondel et al. (2008) suggest the modified version of the algorithm in order to make it faster, giving rise to what is known as the "Louvain method". This algorithm is a modularity maximization algorithm which iteratively optimizes the modularity in a local way and aggregates nodes of the same community (Wang et al., 2014). In this paper, the "Louvain method" has been applied in order to find topical communities.

#####Experiment and analysis

* **Real life data sets and performance metric**
    * used the publicly available data sets in our experiments which are Movielens 100k, Book-Crossing, CIAO, MovieTweetings and Movielens Latest;
    Zhao et al. (2012) introduced a performance evaluation metric which considers both topic and linkage structure.

* **Experiments**
    * purity has its maximum value in each of the five data sets.
    * the reason is that, the topical clusters created in each data set incorporate members which are interested in the same unique topics;

* **Comparison**

    In order to prove the superiority of the results of detecting communities with topic consideration, in this section, we compare the results of topic-oriented community detection, with the results of classical community detection in which no content analysis is performed.

    In the process of classical community detection approach, a community detection algorithm is applied to a network in which the weight of the edges represents the number of communications between relevant nodes. In this condition, no content analysis is done.

    Modularity and Purity has higher values in the topic-oriented framework, since the basic network is partitioned into topical clusters, and each identified community includes members who have the same topic of interest.

[Go to top](#user-content-contents)

---

### Community Detection Projects

#### Analysis of Citation Networks

* **Year**: N/A
* **Authors**: Anita Valmarska, Janez Demšar

##### Introduction

In the scientific world citations are used also to critically analyze or correct earlier work. Intuitively, it can be expected that papers would more often cite other papers from the same research subfield. To confirm this hypothesis, we wanted to find out whether we could detect the research subfields within a single research field, i.e., psychology, using only a citation network of papers published in the given research field.

##### Data collection and network construction

Consequently, we decided to crawl the pages connected with psychology in Wikipedia. From each of the visited pages we collected the references identified by their DOIs in the reference section. This resulted in a collection of 63,826 unique papers.

Next, we queried the Microsoft Academic Research data (MAS) and collected information about the scientific papers citing the initial set of collected papers. This allowed us to construct a citation network whose core contained papers published in the field of psychology. The resulting network consists of 948,791 vertices and 1,539,563 edges.

Due to the nature of our data collection process, we had to perform an initial data pre-processing in order to extract the papers that had a significant impact on the field of psychology. This resulted with a new network of 3,918 vertices connected by 5,732 edges.

##### Community detection and naming the communities

The process of identification of research subfields in the citation network was translated into the problem of community detection. For the purpose of our research, we applied the Louvain method. It is a simple, efficient, and easy to implement method for identifying communities in large networks.

Part of the evaluation of the detected communities was to name them and examine their connections. Due to the vast quantity of available data and unfamiliarity with the field of psychology, we named the communities based on the cosine similarity between our initially collected psychological papers and relevant texts for each of the APA (*American Psychological Association*) divisions of psychology.

##### Results

The community detection algorithm implemented in Pajek detected 52 communities. The smallest cluster included 7 papers, while the largest cluster was constructed of 230 psychological publications.

##### Conclusion

Results obtained by the network analysis and community detection are encouraging. The visual representation of the communities reveals sensible relationships between psychology subfields. However, the nature of data collection and the influence of our subjective judgment on community naming offer opportunities for further improvement. This involves improved data collection, developing new and improved methods for community detection, and employing better measures for text similarity. In further work, we would also like to explore the methodology proposed by Grčar et al.

---

### Comparison of Community Detection methods

#### Community detection algorithms: a comparative analysis

* **Year**: 2010
* **Authors**: Andrea Lancichinetti and Santo Fortunato

Many methods have been developed, using tools and techniques from disciplines like physics, biology, applied mathematics, computer and social sciences.

However, it is still not clear which algorithms are reliable and shall be used in applications. The question of the reliability itself is tricky, as it requires shared definitions of community and partition which are, at present, still missing.

This essentially means that, despite the huge literature on the topic, there is still no agreement among scholars on what a network with communities looks like.

Nevertheless, there has been a silent acceptance of a simple network model, the planted *l-partition model*, which is often used in the literature in various versions. In this model one "plants" a partition, consisting of a certain number of groups of nodes. Each node has a probability *p<sub>in</sub>* of being connected to nodes of its group and a probability *p<sub>out</sub>* of being connected to nodes of different groups.

As long as *p<sub>in</sub>* \> *p<sub>out</sub>* the groups are communities, whereas when *p<sub>in</sub>* <= *p<sub>out</sub>* the network is essentially a random graph, without community structure.

#####GN (Girvan and Newman) benchmark

* The most popular version of the planted *l-partition model* was proposed by Girvan and Newman;
* the graph consists of 128 nodes, each with expected degree 16, which are divided into four groups of 32;
* The GN benchmark is regularly used to test algorithms for community detection. Indeed, algorithms can be compared based on their performance on this benchmark;
* However, the GN benchmark has two drawbacks:
    * all nodes have the same expected degree;
    * all communities have equal size;

    These features are unrealistic, as complex networks are known to be characterized by heterogeneous distributions of degree and community sizes.

#####LFR benchmark

In recent papers, we have introduced a new class of benchmark graphs (LFR benchmark), that generalize the GN benchmark by introducing power law distributions of degree and community size.

The new graphs are a real generalization, in that the GN benchmark is recovered in the limit case in which the exponents of the distributions of degree and community sizes go to infinity. Most community detection algorithms perform very well on the GN benchmark, due to the simplicity of its structure. The LFR benchmark, instead, poses a much harder test to algorithms, and makes it easier to disclose their limits.

Moreover, the LFR benchmark graphs can be built very quickly: the complexity of the construction algorithms is linear in the number of links of the graph, so one can perform tests on very large systems, provided the method at study is fast enough to analyze them.

#####The Algorithms

* **Algorithm of Girvan and Newman (GN)**

    It is the first algorithm of the modern age of community detection in graphs. It is a hierarchical divisive algorithm, in which links are iteratively removed based on the value of their betweenness, which expresses
the number of shortest paths between pairs of nodes that pass through the link.

    In its most popular implementation, the procedure of link removal ends when the modularity of the resulting partition reaches a maximum. The modularity of Newman and Girvan is a well known quality function that estimates the goodness of a partition based on the comparison between the graph at hand and a null model, which is a class of random graphs with the same expected degree sequence of the original graph.

    The algorithm has a complexity *O(N<sup>3</sup>)* on a sparse graph. In the following we will refer to it
as **GN**.

* **Fast greedy modularity optimization by Clauset, Newman and Moore (Clauset et al.)**

    This method is essentially a fast implementation of a previous technique proposed by Newman. Starting from a set of isolated nodes, the links of the original graph are iteratively added such to produce the largest possible increase of the modularity of Newman and Girvan at each step.

    The fast version of Clauset, Newman and Moore, which uses more efficient data structures, has a complexity of *O(N log<sup>2</sup> N)* on sparse graphs.

* **Exhaustive modularity optimization via simulated annealing (simulated annealing)**

    The goal is the same as in the previous algorithm, but the precision of the final estimate of the maximum is far higher, due to the exhaustive optimization, at the expense of the computational speed. The latter cannot be expressed in closed form, as in the cases above, as it depends on the parameters used for the optimization. We will stick to the procedure used by Guimerá and Amaral.

* **Fast modularity optimization by Blondel et al. (Blondel et al.)**

    This is a multistep technique based on a local optimization of Newman-Girvan modularity in the neighborhood of each node. After a partition is identified in this way, communities are replaced by supernodes, yielding a smaller weighted network.

    The procedure is then iterated, until modularity (which is always computed with respect to the original graph) does not increase any further. This method offers a fair compromise between the accuracy of the estimate of the modularity maximum, which is better than that delivered by greedy techniques like the one by Clauset et al. above, and computational complexity, which is essentially linear in the number of links of the graph.

* **Algorithm by Radicchi et al. (Radicchi et al.)**

    This algorithm is in the spirit of that by Girvan and Newman above. In fact, it is a divisive hierarchical method, where links are iteratively removed based on the value of their edge clustering coefficient, which is defined as the ratio between the number of loops based on the link and the largest possible number of loops that
can be based on the link.

    The edge clustering co-efficient is a local measure, so its computation is not so heavy as that of edge betweenness, which yields a significant improvement in the complexity of the algorithm, which is *O(N<sup>2</sup>)* on a sparse graph. Another major difference from the GN algorithm is the stopping criterion of the procedure, which depends on the properties of the communities themselves and not on the values of a quality function like modularity.

    Radicchi et al. considered two types of communities: strong communities are groups of nodes such that the internal degree of each node exceeds its external degree; weak communities are groups of nodes such that the total internal degree of the nodes of the group exceeds their total external degree.

* **Cfinder**

    This is a local algorithm proposed by Palla et al. that looks for communities that may overlap, i.e. share nodes. It was the first paper in the physics literature on community detection to address this problem, which is important in many systems like, e. g., social networks.

    Communities are defined as the largest possible subgraphs that can be explored by rolling k-cliques across the network, where a k-clique rolls by rotating about any of its component (*k* − 1)-cliques (which are links when *k* = 3).

    The complexity of this procedure can be high, as the computational time needed to find all *k*-cliques of a graph is an exponentially growing function of the graph size, but in practical applications the method is rather fast, enabling one to analyze systems with up to 10<sup>5</sup> nodes.

* **Markov Cluster Algorithm (MCL)**

    This is an algorithm developed by S. Van Dongen, which simulates a peculiar diffusion process on the graph. One starts from the right stochastic matrix (or diffusion matrix) of the graph, which is obtained from the adjacency matrix of the original graph by dividing the elements of each row by their sum.

    Then one computes an integer power of this matrix (usually the square), which yields the probability matrix of a random walk after a number of steps equal to the number of powers of the right stochastic matrix considered. This step is called expansion.

    Next, each element of the matrix is raised to some power α, in order to enhance (artificially) the probability of the walker to be trapped within a community. This step is called inflation.

    The expansion and inflation steps are iterated until one obtains the adjacency matrix of a forest (i. e. a disconnected tree), whose components are the communities. This method, widely used in bioinformatics, is strongly dependent on the choice of the parameter α.

    Its complexity can be lowered to *O(Nk<sup>2</sup>)* if, after each inflation steps, only the k largest elements of the resulting matrix are kept, whereas the others are set to zero. In the following we will refer to the method as **MCL**.

* **Structural algorithm by Rosvall and Bergstrom (Infomod)**

    Here the problem of finding the best cluster structure of a graph is turned into the problem of optimally compressing the information on the structure of the graph, so that one can recover as closely
as possible the original structure when the compressed information is decoded.

    This is achieved by computing the minimum of a function which expresses the best tradeoff between the minimal conditional information between the original and the compressed information (maximal faithfulness to the original information) and the maximal compression (least possible information to transmit).

    The optimization of the function is carried out via simulated annealing, which makes the algorithm quite slow, although one could always go for a faster and less accurate optimization. In the following we will refer to the method as **Infomod**.

* **Dynamic algorithm by Rosvall and Bergstrom (Infomap)**

    This technique is based on the same principle as the previous one. The difference is that before one was
compressing the information on the structure of the graph, here one wishes to compress the information
of a dynamic process taking place on the graph, namely a random walk.

    The optimal compression is achieved again by optimizing a quality function, which is the Minimum Description Length of the random walk. Such optimization can be carried out rather quickly with a combination of greedy search and simulated annealing. In the following we will refer to the method as **Infomap**.

* **Spectral algorithm by Donetti and Muñoz (DM)**

    This is a method based on spectral properties of the graph. The idea is that eigenvector components
corresponding to nodes in the same community should have similar values, if communities are well
identified. Donetti and Muñoz focused on the eigenvectors of the Laplacian matrix.

    They considered a limited number of eigenvectors, say g, and represented each node of the graph as a geometric point in an Euclidean g-dimensional space, whose coordinates are the eigenvector components corresponding to the node. The points are then grouped with traditional hierarchical clustering techniques.

    Of the resulting partitions, one picks the one that maximizes the modularity by Newman and Girvan. The method is rather quick when only a few eigenvectors are computed, which is usually the case, as this can be done via the Lanczos method. In the following we will refer to the method as **DM**.

* **Expectation-maximization algorithm by Newman and Leicht (EM)**

    Here Bayesian inference is used to deduce the best fit of a given model to the data
represented by the actual graph structure. The goodness of the fit is expressed by a likelihood
that is maximized by means of the expectation-maximization technique [40].

    This leads to a system of self-consistent equations, that can be solved by iteration starting from suitable initial conditions. The equations can be solved rather quickly and fairly large systems can be analyzed in this way (up until 10<sup>6</sup> nodes).

    A nice feature of the method is that it finds the most relevant group structure of the graph, whether the groups are communities or not (in graphs with multipartite structure the classes are rather anti-communities, as there are very few links inside the groups).

    A drawback of the method is the fact that one needs to feed the number of groups, which is usually not known a *priori*. In the following we will refer to the method as **EM**.

* **Potts model approach by Ronhovde and Nussinov (RN)**

    This method is based on the minimization of the Hamiltonian of a Potts-like spin model, where the spin state represents the membership of the node in a given community. A resolution parameter enables one to span several community scales, from very small to very large communities.

    The relevant scales are identified by checking for the stability of the partitions obtained for given values of the resolution parameter. This is done by computing the similarity of partitions obtained for the same resolution parameter but starting from different initial conditions.

    Peaks in the similarity spectrum correspond to stable/relevant partitions. The method is rather fast, its complexity is slightly superlinear in the number of links of the graph. In the following we will refer to the method as **RN**.

#####Tests on the GN benchmark

As we have explained, for the GN benchmark communities are well defined (in principle) up until a value 3/4 = 0.75 for the mixing parameter. We will indicate the mixing parameter with the symbol *μ<sub>t</sub>* to mean that we refer to topology.

Most methods perform rather well, although all of them start to fail much earlier than the expected threshold of 3/4.

* **Algorithm of Girvan and Newman (GN)**

    The GN algorithm performs about as well as the MCL.

* **Fast greedy modularity optimization by Clauset, Newman and Moore (Clauset et al.)**

    The MCL is better than the method by Radicchi et al., but is outperformed by modularity-based methods (simulated annealing, Clauset et al., Blondel et al.), which generally do quite well on the GN benchmark, something that was already known from the literature.

* **Exhaustive modularity optimization via simulated annealing (simulated annealing)**

    The MCL is better than the method by Radicchi et al., but is outperformed by modularity-based methods (simulated annealing, Clauset et al., Blondel et al.), which generally do quite well on the GN benchmark, something that was already known from the literature.

* **Fast modularity optimization by Blondel et al. (Blondel et al.)**

    The MCL is better than the method by Radicchi et al., but is outperformed by modularity-based methods (simulated annealing, Clauset et al., Blondel et al.), which generally do quite well on the GN benchmark, something that was already known from the literature.

* **Algorithm by Radicchi et al. (Radicchi et al.)**

    The method by Radicchi et al. does not have a remarkable performance either, as it also starts to fail for low values of *μ<sub>t</sub>*, although it does better than the Cfinder.

* **Cfinder**

    The Cfinder fails to detect the communities even when *μ<sub>t</sub>* ∼ 0, when they are very well identified. This is due to the fact that, even when *μ<sub>t</sub>* is small, the probe clique that explores the system manages to pass from one group to the other and yields much larger groups, often spanning the whole graph.

* **Markov Cluster Algorithm (MCL)**

    The MCL is better than the method by Radicchi et al., but is outperformed by modularity-based methods (simulated annealing, Clauset et al., Blondel et al.), which generally do quite well on the GN benchmark, something that was already known from the literature.

* **Structural algorithm by Rosvall and Bergstrom (Infomod)**

    Both methods by Rosvall and Bergstrom have a good performance. In fact, up until *μ<sub>t</sub>*, they always guess the planted partition in four clusters.

* **Dynamic algorithm by Rosvall and Bergstrom (Infomap)**

    Both methods by Rosvall and Bergstrom have a good performance. In fact, up until *μ<sub>t</sub>*, they always guess the planted partition in four clusters.

* **Spectral algorithm by Donetti and Muñoz (DM)**

    The DM and RN methods have a comparable performance as the exhaustive optimization of modularity via simulated annealing.

* **Potts model approach by Ronhovde and Nussinov (RN)**

    The DM and RN methods have a comparable performance as the exhaustive optimization of modularity via simulated annealing.

**Approximate Ranking on the GN benchmark**

* Dynamic algorithm by Rosvall and Bergstrom (Infomap)
* Structural algorithm by Rosvall and Bergstrom (Infomod)
* Exhaustive modularity optimization via simulated annealing (simulated annealing)
* Fast greedy modularity optimization by Clauset, Newman and Moore (Clauset et al.)
* Fast modularity optimization by Blondel et al. (Blondel et al.)
* Spectral algorithm by Donetti and Muñoz (DM)
* Potts model approach by Ronhovde and Nussinov (RN)
* Algorithm of Girvan and Newman (GN)
* Markov Cluster Algorithm (MCL)
* Algorithm by Radicchi et al. (Radicchi et al.)
* Cfinder

#####Tests on the LFR benchmark

The following input parameters are the same for all benchmark graphs used: the average degree is 20, the maximum degree 50, the exponent of the degree distribution is −2 and that of the community size distribution is −1.

* **Undirected and unweighted graphs**

    Modularity-based methods have a rather poor performance, which worsens for larger systems and smaller communities, due to the well known resolution limit of the measure. The only exception is represented by the algorithm by Blondel et al., whose performance is very good, probably because the estimated modularity maximum is not a very good approximation of the real one, which is more likely found by simulated annealing.

    The Cfinder, the MCL and the method by Radicchi et al. do not have impressive performances either, and display a similar pattern, i.e. the performance is severely affected by the size of the communities (for larger communities it gets worse, whereas for small communities it is decent), whereas it looks rather insensitive to the size of the network.

    The DM has a fair performance, but it gets worse if the network size increases.

    The same trend is shown by Infomod, where the performance worsens considerably with the increase of the network size.

    Infomap and RN have the best performances, with the same pattern with respect to the size of the network and of the communities: up to values of *μ<sub>t</sub>* ∼ 1/2 both methods are capable to derive the planted partition in the 100% of cases.

    We conclude that Infomap, the RN method and the method by Blondel et al. are the best performing algorithms on the LFR undirected and unweighted benchmark.

    Since Infomap and the method by Blondel et al. are also very fast, essentially linear in the network size, we wonder how good their performance is on much larger graphs than those considered.

    For this reason we carried out another set of tests of these two algorithms on the LFR benchmark, by considering graphs with 50000 and 100000 nodes. We have done so also because in the tests that can be found in the literature on community detection one typically uses very small graphs, and the performance can change considerably on large graphs.

    Remarkably, the performance of the method by Blondel et al. is worse than on the smaller graphs, whereas that of Infomap is stable and does not seem to be affected.

* **Directed and unweighted graphs**

    Directedness is an essential features of many real networks. Ignoring direction, as one often does or is forced to do, may reduce considerably the information that one can extract from the network structure.

    In particular, neglecting link directedness when looking for communities may lead to partial, or even misleading, results.

    In the literature there has been no benchmark for directed graphs with communities for a long time. However, we have recently extended the LFR benchmark to directed networks, so we are in the position to evaluate the performance of community detection algorithms in this case.

    The presence of directed links is a serious obstacle towards a generalization of an algorithm for community detection. Therefore, very few algorithms currently available are able to handle directed graphs. In the set of methods we consider here, only five can be used as well for directed networks:
    * Fast greedy modularity optimization by Clauset, Newman and Moore (Clauset et al.)
    * Exhaustive modularity optimization via simulated annealing (simulated annealing)
    * Cfinder
    * Dynamic algorithm by Rosvall and Bergstrom (Infomap)
    * Expectation-maximization algorithm by Newman and Leicht (EM)

    The EM method, in its original definition, has actually problems to deal with directed graphs. We present here a comparison of the performances of two methods, exhaustive modularity optimization via simulated annealing and Infomap.

    Here the topological mixing parameter μ t refers to the indegree of the nodes, which are distributed according
to a power law as in the original undirected benchmark, while the outdegree is kept constant for all nodes, a choice made to avoid an unnecessary proliferation of input parameters.

    Again, we considered two different network sizes and ranges for the community size. The other input parameters for the benchmark are the same that we have given previously.

    As expected, modularity optimization shows the same limits that emerged in the previous section. On the other hand, the performance of Infomap is still very good.

* **Undirected and weighted graphs**

    In this section we focus on undirected graphs with weighted links. Weights are also precious sources of information. Just as in the case of link directedness above, neglecting weights may imply a significant limitation of the information on a graph’s properties, concealing features of real systems which may be very important and not deducible from the mere topology.

    Ideally, one should exploit the information from both topology and weights for a reliable analysis of a network. The LFR benchmark has been extended to weighted graphs as well.

    Now there are two mixing parameters, one for topology, which is the same μ t we have defined and used so far, and the other for the weights, *μ<sub>w</sub>* , which is the weighted counter-part of μ<sub>t</sub>, i.e. it expresses the fraction of the strength of the node that lies on links connecting the node to the nodes outside its community, with respect to the total strength of the node.

    We remind that the strength of the node is the sum of the weights of its links. Moreover, there is an additional parameter, i.e. the exponent of the distribution for the strength: we have set it to 1.5 for all realizations. All other parameters are the same as the ones specified in the other sections.

    We consider only three methods:
    * Dynamic algorithm by Rosvall and Bergstrom (Infomap)
    * Markov Cluster Algorithm (MCL);
    * Exhaustive modularity optimization via simulated annealing (simulated annealing)

    The other methods have no weighted counterpart or the code for the weighted version was not available.

    Four choices are used: two choices for the topological mixing parameter *μ<sub>t</sub>* and the two usual ranges of small (S) and big (B) communities that we have used so far. The network size is 5000 nodes in each case. 

    The Infomap by Rosvall and Bergstrom has, once more, a remarkable performance, although it worsens if communities are topologically more mixed (higher *μ<sub>t</sub>*) and larger in size (B).

    The MCL has a fair performance only in one case, for *μ<sub>t</sub>* = 0.5 and small communities, whereas in the other extreme of big topological mixture and big communities it fails for any value of *μ<sub>w</sub>*. Modularity optimization seems to be more sensitive to the community size than to the other parameters.

* **Undirected and unweighted graphs with overlapping communities**

    The fact that communities in real systems often overlap has attracted a lot of attention in the last years, leading to the creation of new algorithms able to deal with this special circumstance, starting from the first work by Palla et al.

    Meanwhile, a few methods have been developed, but none of them has been thoroughly tested, except on a bunch of specific networks taken from the real world. Indeed, there have been no suitable benchmark graphs with overlapping community structure, until recently. In particular, the LFR benchmark has been extended to the case of overlapping communities, and we use it here.

    Of our set of algorithms, only the Cfinder is able to find overlapping communities. In principle also the EM method assigns to each node the probability that it belongs to any community, but then one would need a criterion to define which, among such probability values, is significant and shall be taken or is not significant and shall be neglected. For this reason we report the results of tests carried out with the Cfinder only.

    The topological mixing parameter *μ<sub>t</sub>* is fixed and one varies the fraction of overlapping nodes between communities. We have run the Cfinder for different types of *k*-cliques (*k* indicates the number of nodes of the clique), with *k* = 3, 4, 5, 6.

    In general, we notice that triangles (k = 3) yield the worst performance, whereas 4- and 5-cliques give better results. The algorithm performs better when communities are (on average) smaller and networks larger in size.

#####Summary

We have carried out a comparative analysis of the performances of algorithms for community detection on various graphs: the GN and LFR benchmarks and random graphs.

Link direction, weights and the possibility for communities to overlap have been taken into account in dedicated tests.

We conclude that the Infomap method by Rosvall and Bergstrom is the best performing on the set of benchmarks we have examined here. In particular, its results on the LFR benchmark graphs, which are much more difficult to examine than the GN benchmark graphs, are encouraging about the reliability of the method in applications
to real graphs. Among the other things, the method can be applied to weighted and directed graphs as well, with excellent performances, so it has a large spectrum of potential applications.

The algorithms by Blondel et al. and by Ronhovde and Nussinov (RN) also look very good from our analysis and could be used as well. In fact, for a study of the community structure in real graphs, one could think of using all three methods, to be able to extract some algorithm-independent information.

Furthermore, these methods have a low computational complexity, so one could use them on graphs with millions of nodes and links. On the other hand, the algorithms are not able to account for overlapping communities, so they need to be properly refined to deal with this possibility, which is common in many real systems.

One may object that, despite the features planted in the LFR benchmark, i. e. the fat-tailed distributions of
degree and community size, which are actually observed in real networks, our artificial graphs are still different from real systems.

For instance, the clustering coefficient of the LFR benchmark is very low, due to the very small number of triangles, whereas real networks are characterized by many triangles and consequently a high clustering coefficient.

On the one hand the GN benchmark also has very few triangles and low clustering coefficient (the LFR benchmark is just a generalization of the GN benchmark), nevertheless people have used it extensively for testing algorithms.

On the other hand, nothing forbids to modify the building mechanism of the LFR benchmark so that it does include triangles. This is actually a potentially interesting improvement of the benchmark, that deserves some attention in the future.

Another important remark is in order. Our whole analysis has made use of graphs with a “flat” community structure, without hierarchy. Many real networks instead have a hierarchical community structure, with communities inside other communities.

Good methods must be able to understand when a network has no communities, a flat or a hierarchical community structure. For an analysis of this kind we would need hierarchical benchmarks.

There is actually a hierarchical version of the GN benchmark, not yet one of the LFR benchmark, which is sorely needed. Methods to find communities in multipartite graphs have yet to be tested as well.

[Go to top](#user-content-contents)

#### On Accuracy of Community Structure Discovery Algorithms

* **Year**: 2011
* **Authors**: Günce Keziban Orman, Vincent Labatut, Hocine Cherifi 

##### Community Detection Algorithms

* **Link-Centrality-Based Algorithms**
    * Radetal (Radicchi et al.)
* **Modularity Optimization Algorithms**
    * FastGreedy (FG) (Newman et al.)
    * Louvain (LV) (Blondel et al.)
    * Spinglass (SG) (Reichardt and Bornholdt)
* **Spectral Algorithms**
    * Leading Eigenvector (LEV) (Newman)
    * Commfind (CF) (Donetti and Muñoz)
* **Random-Walk-Based Algorithms**
    * Walktrap (WT) (Pons and Latapy)
    * MarkovCluster (MCL)
* **Information-Based Algorithms**
    * Infomod (IND) (Rosvall and Bergstorm)
    * Infomap (INP) (Rosvall and Bergstorm)
* **Other Algorithms**
    * Label Propagation (LP) (Raghavan et al.)

##### Method

* **Artificial Network Generation**
    * generated benchmark graph using the LFR benchmark;
        * nodes degrees and community sizes are both power-law distributed;
* **Performance Assessment**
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

##### Results

* In all cases Infomap outperforms all the other algorithms under investigation. It succeeds in identifying the communities even for high mixing coefficient values.
* Walktrap, MarkovCluster, SpinGlass and Louvain also have an excellent performance level, although not as good.
* Leading Eigenvector and Commfind are clearly outclassed.
* Label Propagation exhibits very different results for sample networks generated with the same parameters values.
* The network size and the average degree are two other parameters which influence algorithms performance.
* When the network size increases, some algorithms (Infomap, Infomod, Louvain) perform better, some others perform worse (Commfind, SpinGlass, LeadingEigenvector, Louvain, Radetal) and for the rest of the algorithms (Walktrap, FastGreedy, MarkovCluster), the performances does not change.
* For all algorithms, the higher the degree, the better the performance.

[Go to top](#user-content-contents)