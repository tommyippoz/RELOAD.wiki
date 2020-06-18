## Characteristics of RELOAD
Specific characteristics of RELOAD are described in the following lines.

### Domain
RELOAD provides functionalities specific for the evaluation of anomaly detection algorithms intended for binary classification in general. In fact, extensive support is offered for unsupervised algorithms, meta-leraning, sliding window algorithms, automated tailoring of features/indicators, tuning of algorithms parameters.

### Input/output data
Our tool can load data from different kinds of data sources, that may either be CSV or ARFF textual files while a support for data streams is currently under development. In addition, it provides outputs results in CSV files that can be easily manipulated, alongside with PNG images that can be saved by the user, if needed.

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

### Algorithms
RELOAD is able to integrate existing algorithms as well as novel algorithms written by RELOAD users. Further, it offers the opportunity to run different algorithms on data sets and collect scores. To facilitate comparison, RELOAD includes the following algorithms, which are listed below also reporting on the family(ies) they belong, according to categorizations in [1], [15]: 
* K-Means [2] - Clustering
* G-Means[] - Clustering
* Density-Based Spatial Clustering of Applications with Noise (DBSCAN) [] - Clustering
* Histogram-based Outlier Score (HBOS) [20] - Statistical
* One-Class Support Vector Machines (SVM) [23] - Classification
* Isolation Forest [25] - Classification
* k-th Nearest Neighbour (kNN, unsupervised variant in [22]) - Neighbour
* Outlier Detection using Indegree Number (ODIN) [21] - Neighbour 
* Local Outlier Factor (LOF) [19] - Density, Neighbour
* COF [26] - Density, Neighbour
* ABOD [24] - Angle-based
* FastABOD [24] - Angle-Based, Neighbour
* Self-Organizing Maps [] - Neural Network
* Sparse Density Observers (SDO) [] - Density
* Local-Density Cluster-based outlier factor (LDCOF) [] - Clustering, Density
Some of the algorithms were implemented by RELOAD users, while most of them were imported from 
* ELKI (KMeans, ABOD, FastABOD, LOF, COF, kNN, ODIN, DBSCAN, SOS, ISOS) 
* WEKA (IsolationForests) or 
* LibSVM (One-Class SVM) 
and embedded in the code thanks to the AGPL licensing. We thank authors of these three frameworks for their very relevant work. 

![Algorithms and Families](https://github.com/tommyippoz/RELOAD/blob/master/RELOAD/doc/images/algfamilies.png)

### Metrics
The tool computes the most relevant metrics for evaluating anomaly detectors [6], as they were selected surveying research papers. Built-in metrics are reported and discussed in Section III. This offers a comprehensive evaluation with the default configuration of RELOAD. New metrics can be defined if needed.

### Profiling
RELOAD automatically: i) operates to identify the most relevant features/indicators of a data set; ii) evaluates algorithms with multiple input parameters; and iii) checks different voting strategies to decide on an anomaly, given the scores from multiple indicators.

### Usability
The tool has an intuitive GUI to select the target algorithms, define configuration parameters, and select the data sets or data streams. It does not need relevant expertise; for example, it was successfully used by students with only limited experience on monitoring and experimental evaluation.

### Extensibility
RELOAD can be modified to add new algorithms, metrics or voting strategies. It is open source, developed in Java, and available at [17].

## Inputs of the Tool

### Data set, data streams and indicators
We use the term indicators (features) to identify the monitored values that are collected observing the target system. Examples of indicators are the used memory [27], number of cache accesses [29], or number of network packets received in a time interval [28]. We use the term data point to refer to the set of values observed, for all the indicators and for a given data set, at a given instant of time. For example, in a log file, usually a data point corresponds to a row. Noteworthy, we distinguish between training data (TD) and the rest of the data set, that we call evaluation data (ED). Further, we consider only labelled data sets i.e., anomalous data points are explicitly marked. Despite the focus on RELOAD is on unsupervised algorithms, labels are needed to compare the effectiveness of different algorithms or the effectiveness of different parameters’ setup for a given algorithm.

Data sets are read through loaders, or rather configuration files that contain information about the data sets. Through the loaders, RELOAD gathers raw data and metadata from the data set. At the current state of the implementation, default loaders allow connecting to i) CSV, ii) ARFF text files, and ii) MySQL databases. The loaders should specify the data sets type, structures, and the way the dataset is partitioned into TD and ED. RELOAD may also operate with data streams: this requires that the user implements a socket client that listens on the stream and transmits data points in the form of CSV or ARFF strings to the RELOAD server socket. For simplicity, we will only consider data sets in the rest of the discussion.

### Feature Selection Strategy(ies)
The user can and should choose one or more strategies for feature selection that he wants to apply when gathering data. At the current state of the implementation, the tool allows selecting features through Variance, Pearson Correlation, Information Gain strategies, while learner-based alternatives as the ones based on Random Forests are currently under development. Note that different feature selection strategies may be applied sequentially by RELOAD. 

### Algorithms
Currently, RELOAD includes 11 unsupervised anomaly detection algorithms and 6 sliding window algorithm. interfaces are built in the tool, allowing the user to extend existing abstract classes mainly implementing two methods responsible of i) how the algorithm performs its initial training (if empty, as in sliding window algorithms, no training is performed), and ii) calculating the anomaly score the algorithm calculates for a given data point. Since several algorithms were taken from existing frameworks as ELKI and WEKA, wrappers to call and execute such algorithm are already deployed into the tool. When the user chooses which algorithms to execute, he can also propose various configuration parameters of each algorithm (e.g., number k of relevant neighbours for neighbour-based algorithms [21], [24]) through a configuration file: RELOAD will replicate the evaluation multiple times, testing all parameters and reporting on individual scores and highlighting the more convenient parameters’ combination.

### Metrics
RELOAD includes a broad range of metrics to measure the effectiveness of anomaly detectors [6]. Metrics are correct detections (true positives, TP, and true negatives, TN), missed detections (false negatives, FN), wrong detections (false positives, FP), as well as the aggregated metrics [6], precision (P), recall (R), false positive rate (FPR), accuracy (A), F-measure (F1), Matthews coefficient (MCC) and area under ROC curve (AUC). 

All available metrics are computed whenever RELOAD is executed with its default configuration, while a target metric should be selected by the user to rank algorithms and their effectiveness in detecting anomalies. For example, system requirements may suggest reducing the occurrence of missed detections (FN), even at the cost of a higher rate of FP, favouring metrics such as recall instead of precision.

## Components of the tool
This section reports on the main modules that execute and evaluate anomaly detection algorithms. 

### Anomaly Checkers Manager
This component generates and operates a set of anomaly checkers: we define an anomaly checker as a unique couple <feature, algorithm>. For each data point, an anomaly checker is able to decide if an anomaly is raised i.e., the anomaly checker produces an anomaly score.
The features can also be composed features [33]. In fact, the Anomaly Checkers Manager operates to aggregate features using given relations. For example, two indicators as bytes sent per second and bytes received per second may be aggregated using the division operation, creating a composed feature that defines the byte sent/byte received rate per second. Filtered features may be aggregated depending on specific rules e.g., always aggregate all the filtered features into a unique composed feature, or if specific properties are met e.g., two filtered features are highly or loosely coupled [16]. Strategies to create composed features embedded into RELOAD are described later.

### Policies Selector
This component evaluates each anomaly checker according to a metric. More in detail, each anomaly checker is applied on a data set (using the Anomaly Checker Manager), and a score is computed for a given metric. Consequently, the Policies Selector can rank the anomaly checkers, and decide on the most effective ones. 

As selection policies, the Policies Selector includes and applies by default the metrics in [33]:
* BEST x: the x anomaly checkers that have the best ranking according to a specific metric;
* FILTERED y: the y anomaly checkers with the best ranking, filtered to avoid more than one anomaly checker built using the same indicator;
* THRESHOLD z:  all the anomaly checkers that reach a threshold z, for a given metric e.g., Recall > 0.6.
Additional selection policies can be included by updating a configuration file.

### Voter
The Voter combines the outputs of a given set of m anomaly checkers. The Voter applies a voting strategy [14], and identifies a data point as anomalous if at least n out of m anomaly checkers raise an anomaly. The value n can be defined through a configuration file. 

Alternatively, the voter contains the following default voting strategies [33]:
* ALL: the data point is considered anomalous only if all the anomaly checkers identifies an anomaly;
* QUARTER/THIRD/HALF: the data point is considered anomalous only if a quarter/third/half of the m anomaly checkers identifies an anomaly;
* ONE: the data point is evaluated as anomalous if at least one of the m anomaly checker raises an anomaly.
* <n>, where n is the number of checkers that should agree on the anomaly.

### GUI
A simple and intuitive UI allows importing inputs and showing outputs.

## Methodology Used by the Tool
The workflow of RELOAD is depicted in the figure. From left to right, we can observe four phases, namely initial, training, optimization and evaluation. A background process is in charge of automating the execution of the various steps.

![RELOAD Methodology](https://github.com/tommyippoz/RELOAD/blob/Developer/RELOAD/documentation/images/Methodology.png)

### Initial Phase
The operations in the initial phase are performed only once, when setting up the evaluation. The training data TD is an input of this phase, as well as the feature selection strategies FSS the user wants to apply. The indicators are automatically selected according to FSS, removing those not useful for anomaly detection. Selected indicators may then be combined creating composed indicators; selected indicators and composed indicators build the filtered indicators.
Only the resulting set of filtered indicators will be used in the following steps of the methodology. Algorithms are also an input of this phase: anomaly checkers are built using the selected algorithms and the filtered indicators. This phase is mostly realized by the components Anomaly Checkers Manager and GUI.

### Training Phase
The training phase produces the list of Scored Anomaly Checkers (SAC) using the TD. First, the input metrics are imported. A specific metric, that we call target metric, is selected by the user (through the GUI). It is up to the user to understand the target metric that is more relevant for the system under analysis. Then, multiple instances of each checker defined in the initial phase are generated, one for each possible value of algorithm’s parameter(s). 

At this stage, RELOAD partitions the TD in two sets: checkers_train and checkers_test, e.g., 70%-30% split. Then, it uses the checkers_train to train the anomaly checkers, and it uses the checkers_test as evaluation of the performance of the anomaly checkers, according to the target metric. This allows associating quantitative values to each anomaly checker: the checkers are now scored anomaly checkers (SAC) and can be ordered by score. 

For example, consider an experiment with two datasets, D1 and D2, using the kNN algorithm with k ϵ {3, 5, 10}. RELOAD generates two checkers, AC1 = <D1, kNN> and AC2 = <D2, kNN>, and each checker is instantiated three times: AC1 = {<D1, kNN(3)>, <D1, kNN(5)>, <D1, kNN(10)>} and AC2 = {<D2, kNN(3)>, <D2, kNN(5)>, <D2, kNN(10)>}. Each instance of kNN is trained using checkers_train; then, instances of each anomaly checker AC1 and AC2 are scored using checkers_test to extract the instance of AC1 and AC2 that guaranteed higher scores according to the target metric.

As a final remark, the user may tune the k parameter in Figure 3 to achieve k-fold cross validation [34], which is largely adopted in the machine learning domain to reduce biases derived by inadvertently overfitting the model to the training set.

### Optimization Phase
RELOAD users may want to apply combinations of selection policies and voting strategies to understand i) the optimal set of the scored anomaly checkers, and ii) the best voting strategy to decide if a data point is anomalous. The optimization phase is consequently started. Noteworthy, this phase is optional: it is skipped if RELOAD users are satisfied with executing all the scored anomaly checkers on the ED with no aggregations i.e., having individual results for all the scored anomaly checkers. In the optimization phase, selection policies are applied on the scored anomaly checkers. 

This allows identifying sets of scored anomaly checkers that satisfy the selection policies. Each of these sets is then matched to the voting strategies. The optimization phase terminates with the definition of pairs <set of scored anomaly checkers, voting strategy>. This phase is mostly realized thanks to the Policies Selector and the Voter components.

### Evaluation Phase
Last, in the evaluation phase, all the pairs <set of scored anomaly checkers, voting strategy> are exercised on the ED, to investigate which data points are anomalous. Comparing the outcomes of the evaluation with the labels in the ED, the results are finally computed, for the various metrics. This phase is performed mostly by background processes, with the support of the Anomaly Checkers Manager and the GUI, that visualizes results.