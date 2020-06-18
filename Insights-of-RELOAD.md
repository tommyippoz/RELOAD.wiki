## Characteristics of RELOAD
Specific characteristics of RELOAD are described in the following lines.

### Domain
RELOAD provides functionalities specific for the evaluation of anomaly detection algorithms intended for binary classification in general. In fact, extensive support is offered for unsupervised algorithms, meta-leraning, sliding window algorithms, automated tailoring of features/indicators, tuning of algorithms parameters.

### Input/output data
Our tool can load data from different kinds of data sources, that may either be CSV or ARFF textual files while a support for data streams is currently under development. In addition, it provides outputs results in CSV files that can be easily manipulated, alongside with PNG images that can be saved by the user, if needed.

### Automatic Tuning
RELOAD automatically: i) operates to identify the most relevant features/indicators of a data set; ii) evaluates algorithms with multiple input parameters; and iii) uses the most promising (given training set scores) parameter combination to decide on an anomaly for validation.

### Usability
The tool has an intuitive GUI to select the target algorithms, define configuration parameters, and select the data sets or data streams. It does not need relevant expertise; for example, it was successfully used by students with only limited experience on monitoring and experimental evaluation.

### Extensibility
RELOAD can be modified to add new algorithms, metrics or voting strategies. For any question, please contact the developers.

## Inputs of the Tool

### Dataset, data streams and features
We use the term features to identify the values that are collected observing a target system and which build the dataset. Examples of featuresare the used memory [27], number of cache accesses [29], or number of network packets received in a time interval [28]. We use the term data point to refer to the set of feature values obtained at a given instant of time. For example, in a log file, usually a data point corresponds to a row.  

Further, we consider only labelled data sets i.e., anomalous data points are explicitly marked. Despite the focus on RELOAD is on unsupervised algorithms, labels are needed to compare the effectiveness of different algorithms or the effectiveness of different parameters’ setup for a given algorithm.

Data sets are read through loaders, or rather configuration files that contain information about how to fetch data from datasets. Through the loaders, RELOAD gathers raw data and metadata from the data set, either a CSV of ARFF file. The loaders should specify the data sets type, structures, and the way the dataset is partitioned into train data and validation data. RELOAD may also operate with data streams: this requires that the user implements a socket client that listens on the stream and transmits data points in the form of CSV or ARFF strings to the RELOAD server socket. As this feature is not currently implemented, we will only consider data sets in the rest of the discussion.

### Feature Selection
Once datasets are loaded, the user may want and should apply feature selection techniques [16], to filter out indicators that will not provide algorithms with actionable data for the purpose of identifying errors or attacks. While some built-in strategies are customized, e.g., variance, Pearson correlation [16], a big pool of feature selection strategies as information gain stem from the implementations in the WEKA [5] framework. Currently Implemented feature selectors are:
* Variance
* Pearson Correlation
* Chi-Squared - WEKA
* Information Gain - WEKA
* Gain Ratio - WEKA
* Principal Component Analysis - WEKA
* (Wrapper) Random Forest - WEKA
* (Wrapper) J48 Tree - WEKA
* (Wrapper) OneR ranker - WEKA

![FeatureSelectors](https://github.com/tommyippoz/RELOAD/blob/master/RELOAD/doc/images/featureselection.png)

### Algorithms
RELOAD is able to integrate existing algorithms as well as novel algorithms written by RELOAD users. Further, it offers the opportunity to run different algorithms on data sets and collect scores. To facilitate comparison, RELOAD includes the following algorithms, which are listed below also reporting on the family(ies) they belong, according to categorizations in [1], [15]: 
* K-Means [2] - Clustering
* G-Means[49] - Clustering
* Density-Based Spatial Clustering of Applications with Noise (DBSCAN) [44] - Clustering
* Histogram-based Outlier Score (HBOS) [20] - Statistical
* One-Class Support Vector Machines (SVM) [23] - Classification
* Isolation Forest [25] - Classification
* k-th Nearest Neighbour (kNN, unsupervised variant in [22]) - Neighbour
* Outlier Detection using Indegree Number (ODIN) [21] - Neighbour 
* Local Outlier Factor (LOF) [19] - Density, Neighbour
* COF [26] - Density, Neighbour
* ABOD [24] - Angle-based
* FastABOD [24] - Angle-Based, Neighbour
* Self-Organizing Maps [48] - Neural Network
* Sparse Density Observers (SDO) [47] - Density
* Local-Density Cluster-based outlier factor (LDCOF) [50] - Clustering, Density
* Stochastic Outlier Selection (SOS) [46] - Statistical
* I-Stochastic Outlier Selection (ISOS) [43] - Statistical, Neighbour

![Algorithms and Families](https://github.com/tommyippoz/RELOAD/blob/master/RELOAD/doc/images/algfamilies.png)

Some of the algorithms were implemented by RELOAD users, while most of them were imported from 
* ELKI (KMeans, ABOD, FastABOD, LOF, COF, kNN, ODIN, DBSCAN, SOS, ISOS) 
* WEKA (IsolationForests) or 
* LibSVM (One-Class SVM) 
and embedded in the code thanks to the AGPL licensing. We thank authors of these three frameworks for their very relevant work. 

### Metrics
RELOAD includes a broad range of metrics to measure the effectiveness of anomaly detectors [6]. Metrics are correct detections (true positives, TP, and true negatives, TN), missed detections (false negatives, FN), wrong detections (false positives, FP), as well as the aggregated metrics [6], precision (P), recall (R), false positive rate (FPR), accuracy (A), F-measure (F1), Matthews coefficient (MCC) and area under ROC curve (AUC). 

All available metrics are computed whenever RELOAD is executed with its default configuration, while a target metric should be selected by the user to rank algorithms and their effectiveness in detecting anomalies. For example, system requirements may suggest reducing the occurrence of missed detections (FN), even at the cost of a higher rate of FP, favouring metrics such as recall instead of precision.

### GUI
A simple and intuitive UI allows importing inputs and showing outputs.