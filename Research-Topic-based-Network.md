> [Home](https://github.com/SergiuTripon/msc-thesis-na-epsrc/wiki/) ▸ [Data](https://github.com/SergiuTripon/msc-thesis-na-epsrc/wiki/Data/) ▸ Research Topic-based Network

---

## Contents

* **1. [Plan A](#user-content-1-plan-a)**
    * 1.1 [EPSRC Tree](#user-content-11-epsrc-tree)
    * 1.2 [Description](#user-content-12-description)
    * 1.3 [Statistics](#user-content-13-statistics)
    * 1.4 [Workflow](#user-content-14-workflow)
* **2. [Plan B](#user-content-2-plan-b)**
    * 2.1 [EPSRC Tree](#user-content-21-epsrc-tree)
    * 2.2 [Description](#user-content-22-description)
    * 2.3 [Statistics](#user-content-23-statistics)
    * 2.4 [Workflow](#user-content-24-workflow)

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
    <th colspan="5"><b>Current</b></th>
  </tr>
  <tr>
    <td align="center">Nodes</td>
    <td align="center">Edges</td>
    <td align="center">Type</td>
    <td align="center">Weighted</td>
    <td align="center">Connected</td>
  </tr>
  <tr>
    <td align="center">223</td>
    <td align="center">2008</td>
    <td align="center">Directed</td>
    <td align="center">Yes</td>
    <td align="center">Yes</td>
  </tr>
  <tr>
    <td align="center">Avg. Degree</td>
    <td align="center">Avg. Weighted<br>Degree</td>
    <td align="center">Diameter</td>
    <td align="center">Radius</td>
    <td align="center">Density</td>
  </tr>
  <tr>
    <td align="center">18.009</td>
    <td align="center">54.897</td>
    <td align="center">8.0</td>
    <td align="center">3.0</td>
    <td align="center">0.081</td>
  </tr>
  <tr>
    <td align="center" colspan="2">Modularity</td>
    <td align="center">Communities</td>
    <td align="center" colspan="2">Weak Components</td>
  </tr>
  <tr>
    <td align="center" colspan="2">0.319</td>
    <td align="center">7</td>
    <td align="center" colspan="2">1</td>
  </tr>
  <tr>
    <td align="center" colspan="2">Node Closeness</td>
    <td align="center">Node Betweenness</td>
    <td align="center"colspan="2">Edge Betweenness</td>
  </tr>
  <tr>
    <td align="center" colspan="2">0.370</td>
    <td align="center">185.088</td>
    <td align="center" colspan="2">32.882</td>
  </tr>
  <tr>
    <td align="center" colspan="2">Avg. Clustering Coeff.</td>
    <td align="center" colspan="3">Eigenvector Centrality</td>
  </tr>
  <tr>
    <td align="center" colspan="2">0.597</td>
    <td align="center" colspan="3">0.048</td>
  </tr>
  <tr>
    <td align="center" colspan="5">Avg. Path Length</td>
  </tr>
  <tr>
    <td align="center" colspan="5">2.395</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="5"><b>2000-2010</b></th>
  </tr>
  <tr>
    <td align="center">Nodes</td>
    <td align="center">Edges</td>
    <td align="center">Type</td>
    <td align="center">Weighted</td>
    <td align="center">Connected</td>
  </tr>
  <tr>
    <td align="center">208</td>
    <td align="center">3592</td>
    <td align="center">Undirected</td>
    <td align="center">Yes</td>
    <td align="center">No</td>
  </tr>
  <tr>
    <td align="center">Avg. Degree</td>
    <td align="center">Avg. Weighted<br>Degree</td>
    <td align="center">Diameter</td>
    <td align="center">Radius</td>
    <td align="center">Density</td>
  </tr>
  <tr>
    <td align="center">34.538</td>
    <td align="center">222.933</td>
    <td align="center">7.0</td>
    <td align="center">1.0</td>
    <td align="center">0.167</td>
  </tr>
  <tr>
    <td align="center" colspan="2">Modularity</td>
    <td align="center">Communities</td>
    <td align="center" colspan="2">Weak Components</td>
  </tr>
  <tr>
    <td align="center" colspan="2">0.226</td>
    <td align="center">7</td>
    <td align="center" colspan="2">2</td>
  </tr>
  <tr>
    <td align="center" colspan="2">Node Closeness</td>
    <td align="center">Node Betweenness</td>
    <td align="center" colspan="2">Edge Betweenness</td>
  </tr>
  <tr>
    <td align="center" colspan="2">0.221</td>
    <td align="center">145.778</td>
    <td align="center" colspan="2">14.320</td>
  </tr>
  <tr>
    <td align="center" colspan="2">Avg. Clustering Coeff.</td>
    <td align="center" colspan="3">Eigenvector Centrality</td>
  </tr>
  <tr>
    <td align="center" colspan="2">0.590</td>
    <td align="center" colspan="3">0.031</td>
  </tr>
  <tr>
    <td align="center" colspan="5">Avg. Path Length</td>
  </tr>
  <tr>
    <td align="center" colspan="5">2.077</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="5"><b>1990-2000</b></th>
  </tr>
  <tr>
    <td align="center">Nodes</td>
    <td align="center">Edges</td>
    <td align="center">Type</td>
    <td align="center">Weighted</td>
    <td align="center">Connected</td>
  </tr>
  <tr>
    <td align="center">136</td>
    <td align="center">748</td>
    <td align="center">Undirected</td>
    <td align="center">Yes</td>
    <td align="center">Yes</td>
  </tr>
  <tr>
    <td align="center">Avg. Degree</td>
    <td align="center">Avg. Weighted<br>Degree</td>
    <td align="center">Diameter</td>
    <td align="center">Radius</td>
    <td align="center">Density</td>
  </tr>
  <tr>
    <td align="center">11</td>
    <td align="center">37.221</td>
    <td align="center">12.0</td>
    <td align="center">3.0</td>
    <td align="center">0.081</td>
  </tr>
  <tr>
    <td align="center" colspan="2">Modularity</td>
    <td align="center">Communities</td>
    <td align="center" colspan="2">Weak Components</td>
  </tr>
  <tr>
    <td align="center" colspan="2">0.322</td>
    <td align="center">6</td>
    <td align="center" colspan="2">1</td>
  </tr>
  <tr>
    <td align="center" colspan="2">Node Closeness</td>
    <td align="center">Node Betweenness</td>
    <td align="center" colspan="2">Edge Betweenness</td>
  </tr>
  <tr>
    <td align="center" colspan="2">0.309</td>
    <td align="center">135.211</td>
    <td align="center" colspan="2">36.856</td>
  </tr>
  <tr>
    <td align="center" colspan="2">Avg. Clustering Coeff.</td>
    <td align="center" colspan="3">Eigenvector Centrality</td>
  </tr>
  <tr>
    <td align="center" colspan="2">0.453</td>
    <td align="center" colspan="3">0.046</td>
  </tr>
  <tr>
    <td align="center" colspan="5">Avg. Path Length</td>
  </tr>
  <tr>
    <td align="center" colspan="5">2.540</td>
  </tr>
</table>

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

### 2.3 Statistics

<table>
  <tr>
    <th colspan="5"><b>Current</b></th>
  </tr>
  <tr>
    <td align="center">Nodes</td>
    <td align="center">Edges</td>
    <td align="center">Type</td>
    <td align="center">Weighted</td>
    <td align="center">Connected</td>
  </tr>
  <tr>
    <td align="center">225</td>
    <td align="center">5192</td>
    <td align="center">Undirected</td>
    <td align="center">Yes</td>
    <td align="center">Yes</td>
  </tr>
  <tr>
    <td align="center">Avg. Degree</td>
    <td align="center">Avg. Weighted<br>Degree</td>
    <td align="center">Diameter</td>
    <td align="center">Radius</td>
    <td align="center">Density</td>
  </tr>
  <tr>
    <td align="center">46.151</td>
    <td align="center">352.560</td>
    <td align="center">12.0</td>
    <td align="center">2.0</td>
    <td align="center">0.206</td>
  </tr>
  <tr>
    <td align="center" colspan="2">Modularity</td>
    <td align="center">Communities</td>
    <td align="center" colspan="2">Weak Components</td>
  </tr>
  <tr>
    <td align="center" colspan="2">0.322</td>
    <td align="center">6</td>
    <td align="center" colspan="2">1</td>
  </tr>
  <tr>
    <td align="center" colspan="2">Node Closeness</td>
    <td align="center">Node Betweenness</td>
    <td align="center" colspan="2">Edge Betweenness</td>
  </tr>
  <tr>
    <td align="center" colspan="2">0.409</td>
    <td align="center">143.446</td>
    <td align="center" colspan="2">11.070</td>
  </tr>
  <tr>
    <td align="center" colspan="2">Avg. Clustering Coeff.</td>
    <td align="center" colspan="3">Eigenvector Centrality</td>
  </tr>
  <tr>
    <td align="center" colspan="2">0.715</td>
    <td align="center" colspan="3">0.136</td>
  </tr>
  <tr>
    <td align="center" colspan="5">Avg. Path Length</td>
  </tr>
  <tr>
    <td align="center" colspan="5">1.925</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="5"><b>2000-2010</b></th>
  </tr>
  <tr>
    <td align="center">Nodes</td>
    <td align="center">Edges</td>
    <td align="center">Type</td>
    <td align="center">Weighted</td>
    <td align="center">Connected</td>
  </tr>
  <tr>
    <td align="center">218</td>
    <td align="center">4804</td>
    <td align="center">Undirected</td>
    <td align="center">Yes</td>
    <td align="center">Yes</td>
  </tr>
  <tr>
    <td align="center">Avg. Degree</td>
    <td align="center">Avg. Weighted<br>Degree</td>
    <td align="center">Diameter</td>
    <td align="center">Radius</td>
    <td align="center">Density</td>
  </tr>
  <tr>
    <td align="center">44.073</td>
    <td align="center">256.440</td>
    <td align="center">7.0</td>
    <td align="center">2.0</td>
    <td align="center">0.203</td>
  </tr>
  <tr>
    <td align="center" colspan="2">Modularity</td>
    <td align="center">Communities</td>
    <td align="center" colspan="2">Weak Components</td>
  </tr>
  <tr>
    <td align="center" colspan="2">0.177</td>
    <td align="center">7</td>
    <td align="center" colspan="2">1</td>
  </tr>
  <tr>
    <td align="center" colspan="2">Node Closeness</td>
    <td align="center">Node Betweenness</td>
    <td align="center" colspan="2">Edge Betweenness</td>
  </tr>
  <tr>
    <td align="center" colspan="2">0.428</td>
    <td align="center">138.747</td>
    <td align="center" colspan="2">11.220</td>
  </tr>
  <tr>
    <td align="center" colspan="2">Avg. Clustering Coeff.</td>
    <td align="center" colspan="3">Eigenvector Centrality</td>
  </tr>
  <tr>
    <td align="center" colspan="2">0.714</td>
    <td align="center" colspan="3">0.106</td>
  </tr>
  <tr>
    <td align="center" colspan="5">Avg. Path Length</td>
  </tr>
  <tr>
    <td align="center" colspan="5">1.935</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="5"><b>1990-2000</b></th>
  </tr>
  <tr>
    <td align="center">Nodes</td>
    <td align="center">Edges</td>
    <td align="center">Type</td>
    <td align="center">Weighted</td>
    <td align="center">Connected</td>
  </tr>
  <tr>
    <td align="center">202</td>
    <td align="center">3891</td>
    <td align="center">Undirected</td>
    <td align="center">Yes</td>
    <td align="center">Yes</td>
  </tr>
  <tr>
    <td align="center">Avg. Degree</td>
    <td align="center">Avg. Weighted<br>Degree</td>
    <td align="center">Diameter</td>
    <td align="center">Radius</td>
    <td align="center">Density</td>
  </tr>
  <tr>
    <td align="center">38.525</td>
    <td align="center">155.911</td>
    <td align="center">5.0</td>
    <td align="center">2.0</td>
    <td align="center">0.192</td>
  </tr>
  <tr>
    <td align="center" colspan="2">Modularity</td>
    <td align="center">Communities</td>
    <td align="center" colspan="2">Weak Components</td>
  </tr>
  <tr>
    <td align="center" colspan="2">0.190</td>
    <td align="center">6</td>
    <td align="center" colspan="2">1</td>
  </tr>
  <tr>
    <td align="center" colspan="2">Node Closeness</td>
    <td align="center">Node Betweenness</td>
    <td align="center" colspan="2">Edge Betweenness</td>
  </tr>
  <tr>
    <td align="center" colspan="2">0.441</td>
    <td align="center">125.680</td>
    <td align="center" colspan="2">11.742</td>
  </tr>
  <tr>
    <td align="center" colspan="2">Avg. Clustering Coeff.</td>
    <td align="center" colspan="3">Eigenvector Centrality</td>
  </tr>
  <tr>
    <td align="center" colspan="2">0.697</td>
    <td align="center" colspan="3">0.115</td>
  </tr>
  <tr>
    <td align="center" colspan="5">Avg. Path Length</td>
  </tr>
  <tr>
    <td align="center" colspan="5">1.952</td>
  </tr>
</table>

[Back to Top](#top)

---

### 2.4 Workflow

![alt text](https://github.com/SergiuTripon/msc-thesis-na-epsrc/blob/master/wiki/images/topic_network_plan_b_flow_chart.png "Research Topic-based Network (B) - Flow Chart")

[Enlarge image](https://raw.githubusercontent.com/SergiuTripon/msc-thesis-na-epsrc/master/wiki/images/topic_network_plan_b_flow_chart.png?token=AJsbIwc9EmavkR6LeMUeYAXkoBf26Hnpks5XdDnTwA%3D%3D)

[Back to Top](#top)