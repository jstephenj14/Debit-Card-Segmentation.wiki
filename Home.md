This repository consists of the SAS code that I developed and deployed to perform customer segmentation for one of my clients. The segmentation is done on debit card transaction data.

The repository consists of five main files that detail the entire process, stage by stage. A brief description of the stages as well as accompanying graphs are shown below (the links lead to code deployed for each process):

[**Stage 1 - Data Collation**](https://github.com/jstephenj14/Debit-Card-Segmentation/blob/master/Stage%201%20-%20Data%20Collation.sas)- This primary stage of the process collects data from a variety of sources and consolidates them all to derive a customer level data source containing five attributes. Their derivation are described in this chart: 

![](https://s14.postimg.org/yoa7k5k69/Data_Collation.png)

[**Stage 2 - Data Cleaning**](https://github.com/jstephenj14/Debit-Card-Segmentation/blob/master/Stage%202%20-%20Data%20Cleaning.sas)- At this stage, the collated data is plotted to identify and treat outliers. Data is also transformed (using log functions) and standardized as well. Standardized values are used to profile clusters (discussed in Stage 5) while transformed values help arrive at stable clustering solutions. For example, the variables mean_txn_amt and mean_gap are treated and transformed like below:

![](https://s13.postimg.org/uloyyp0t3/Data_Cleaning.png)

[**Stage 3 - Clustering Process**](https://github.com/jstephenj14/Debit-Card-Segmentation/blob/master/Stage%203%20-%20Clustering%20Process.SAS)- After data is cleaned and transformed, the viable number of clusters was identified using
