> [Home](https://github.com/SergiuTripon/msc-thesis-na-epsrc/wiki/) ▸ [Data](https://github.com/SergiuTripon/msc-thesis-na-epsrc/wiki/Data/) ▸ Research Topic-based Network

---

## Contents

* **1. [Plan A](#user-content-1-plan-a)**
    * 1.1 [EPSRC Tree](#user-content-11-epsrc-tree)
    * 1.2 [Description](#user-content-12-description)
    * 1.3 [Workflow](#user-content-13-workflow)
* **2. [Plan B](#user-content-2-plan-b)**
    * 2.1 [EPSRC Tree](#user-content-21-epsrc-tree)
    * 2.2 [Description](#user-content-22-description)
    * 2.3 [Workflow](#user-content-23-workflow)

## 1. Plan A

Research topics linked through research grants.

### 1.1 EPSRC Tree

* Research Topics
    * Grants

**Example link**: [http://gow.epsrc.ac.uk/NGBOListTopics.aspx](http://gow.epsrc.ac.uk/NGBOListTopics.aspx)

[Back to Top](#top)

---

### 1.2 Description

* **Type**: Undirected
* **Nodes**: Research Topics
* **Node Size**: Number and Value of Research Grants related to the Research Topics
* **Edges**: Common Research Grants
* **Edge Weight**: Number and Value of Common Research Grants

---

### 1.3 Statistics

<table>
  <tr>
    <td colspan="5"><b>Network Overview</b></td>
  </tr>
  <tr>
    <td>Nodes</td>
    <td>Edges</td>
    <td>Type</td>
    <td>Weighted</td>
    <td>Connected</td>
  </tr>
  <tr>
    <td>223</td>
    <td>2008</td>
    <td>Directed</td>
    <td>Yes</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td>Average Degree</td>
    <td>Diameter</td>
    <td>Radius</td>
    <td>Density</td>
    <td>Weak Components</td>
  </tr>
  <tr>
    <td>18.009</td>
    <td>8.0</td>
    <td>3.0</td>
    <td>0.081</td>
    <td>1</td>
  </tr>
  <tr>
    <td>Node Closeness</td>
    <td>Node Betweenness</td>
    <td>Edge Betweenness</td>
  </tr>
  <tr>
    <td>0.370</td>
    <td>185.088</td>
    <td>32.882</td>
  </tr>
  <tr>
    <td colspan="5"><b>Node Overview</b></td>
  </tr>
  <tr>
    <td>Average Clustering Coefficient</td>
    <td>Eigenvector Centrality</td>
  </tr>
  <tr>
    <td>0.597</td>
    <td>0.048</td>
  </tr>
</table>

#### 1.3.1 Current

##### 1.3.1 Network Overview

* **Nodes**: 223
* **Edges**: 2008
* **Type**: Undirected
* **Weighted**: Yes
* **Average Degree**: 18.009
* **Diameter**: 8.0
* **Radius**: 3.0
* **Density**: 0.081
* **Weak Components**: 1
* **Node Closeness**: 0.370
* **Node Betweenness**: 185.088
* **Edge Betweenness**: 32.882

#### 1.3.2 Node Overview

* **Average Clustering Coefficient**: 0.597
* **Eigenvector Centrality**: 0.048

#### 1.3.3 Edge Overview

* **Average Path Length**: 2.395

[Back to Top](#top)

---

### 1.4 Workflow

![alt text](https://github.com/SergiuTripon/msc-thesis-na-epsrc/blob/master/wiki/images/topic_network_plan_a_flow_chart.png "Research Topic-based Network (A) - Flow Chart")

[Enlarge image](https://raw.githubusercontent.com/SergiuTripon/msc-thesis-na-epsrc/master/wiki/images/topic_network_plan_a_flow_chart.png?token=AJsbI8b5MS0gbrsmxf1jC1TDBM3DxIkOks5XdDm5wA%3D%3D)

[Back to Top](#top)

## 2. Plan B

Research topics linked through researchers.

### 2.1 EPSRC Tree

* Research Grants
    * Researchers
        * Research Topics

**Example link**: [http://gow.epsrc.ac.uk/NGBOListTopics.aspx](http://gow.epsrc.ac.uk/NGBOListTopics.aspx)

[Back to Top](#top)

---

### 2.2 Description

* **Type**: Undirected
* **Nodes**: Research Topics
* **Node Size**: Number of Researchers related to the Research Topics
* **Edges**: Common Researchers
* **Edge Weight**: Number of Common Researchers

[Back to Top](#top)

---

### 2.3 Workflow

![alt text](https://github.com/SergiuTripon/msc-thesis-na-epsrc/blob/master/wiki/images/topic_network_plan_b_flow_chart.png "Research Topic-based Network (B) - Flow Chart")

[Enlarge image](https://raw.githubusercontent.com/SergiuTripon/msc-thesis-na-epsrc/master/wiki/images/topic_network_plan_b_flow_chart.png?token=AJsbIwc9EmavkR6LeMUeYAXkoBf26Hnpks5XdDnTwA%3D%3D)

[Back to Top](#top)