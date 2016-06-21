### Scope

EPSRC is one of the UK’s research councils.

Recently, Dr. Shi Zhou, attended a talk where an EPSRC officer said there were a lot complains about the way they defined research areas and research communities.

The officer said it was not clear how fine or coarse they should be divided into, and they should be constantly changed to reflect the funding and research trend.

This reminded Dr. Zhou about the community detection methods and the concept of modularity. The issue can addressed if the problem is properly defined.

EPRSC’s research funding data, which is publicly available online, can be used. Each funding record includes a lot of useful information, from which we can construct and analyse the researchers network (for research communities) as well as the keywords network (for research areas).

Taking into account the volume of funding, the application successful rate, and the change of these values over years, may reveal more interesting insights.

---

### Research Questions

---

### Value

---

### Literature Survey

The Literature Survey can be accessed by clicking [here](https://github.com/SergiuTripon/msc-thesis-na-epsrc/wiki/Literature-Survey).

---

### Data

#### Research topic-based network

* **Type**: Undirected
* **Nodes**: Research Topics
* **Node Size**: Number and Value of Research Grants related to the Research Topics
* **Edges**: Common Research Grants
* **Edge Weight**: Number and Value of Common Research Grants

![alt text](https://github.com/SergiuTripon/msc-thesis-na-epsrc/blob/master/wiki/images/topic_network_flow_chart.png "Research Topic-based Network - Flow Chart")

Click [here](https://raw.githubusercontent.com/SergiuTripon/msc-thesis-na-epsrc/master/wiki/images/topic_network_flow_chart.png?token=AJsbIy_GNrgYXgOe7FEg-9Jn35_W4NvOks5XcvbHwA%3D%3D) to see full image.

#### Researcher-based network

##### Plan A

* **Type**: Undirected
* **Nodes**: Researchers
* **Node Size**: Number and Value (Maybe) of Research Topics related to Researchers
* **Edges**: Common Research Topics
* **Edge Weight**: Number and Value (Maybe) of Common Research Topics 

![alt text](https://github.com/SergiuTripon/msc-thesis-na-epsrc/blob/master/wiki/images/researcher_network_plan_a_flow_chart.png "Researcher-based Network (Plan A) - Flow Chart")

Click [here](https://raw.githubusercontent.com/SergiuTripon/msc-thesis-na-epsrc/master/wiki/images/researcher_network_plan_a_flow_chart.png?token=AJsbIy46PckQERxMkj9Bia1HHONFeaymks5XcvbswA%3D%3D) to see full image.

##### Plan B

* **Type**: Undirected
* **Nodes**: Researchers
* **Node Size**: Number and Value of Research Grants related to the Researchers
* **Edges**: Common Research Grants
* **Edge Weight**: Number and Value of Common Research Grants

![alt text](https://github.com/SergiuTripon/msc-thesis-na-epsrc/blob/master/wiki/images/researcher_network_plan_b_flow_chart.png "Researcher-based Network (Plan B) - Flow Chart")

Click [here](https://raw.githubusercontent.com/SergiuTripon/msc-thesis-na-epsrc/master/wiki/images/researcher_network_plan_b_flow_chart.png?token=AJsbIyRvnzwz9j71-bg3knS0UzWjIsY5ks5XcvcHwA%3D%3D) to see full image.

---

### Algorithms

#### Dynamic algorithm by Rosvall and Bergstrom (Infomap)
#### Algorithm of Girvan and Newman (GN)

---

### Tools

#### IDEs

* **PyCharm**
    * develop web-scraper
    * integrate analysis and visualisation tools 

#### Spreadsheet

* **Microsoft Excel**

#### Analysis and Visualisation

* **iGraph**
    * 10 functions related to communities
    * analysing the networks
    * visualising the networks
    * applying community detection algorithms to the networks
* **NetworkX**
    * 6 functions related to communities
    * analysing the networks
    * visualising the networks
    * applying community detection algorithms to the networks
* **Stanford SNAP**
    * 4 functions related to communities
    * analysing the networks
    * visualising the networks
    * applying community detection algorithms to the networks
* **Gephi**
    * visualising networks quickly
    * exporting network in various formats
* **Graphistry**
    * visualising networks quickly
    * performing basic analysis on the networks
    * visualising the networks
    * loading and visualising extremely large networks