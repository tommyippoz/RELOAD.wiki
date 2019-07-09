# Configuring RELOAD
Once started, RELOAD shows the GUI in Figure 3.

## Setup Box
Starting from the “Setup” box, we first want to define the reference metric e.g., F-Measure in Figure 3) and strategies to select indicators/features and aggregate them to create composed indicators. For this case study we selected VARIANCE(3) and INFORMATION_GAIN(0.05) feature selection strategies. 

The other options of the “Setup” box allow choosing how to create composed indicators, which for this case study is executed whenever the Pearson correlation index between two or more selected indicators is more than 0.8 – PEARSON(0.8) -, and to choose which of the phases in Figure 3 the user wants to execute. To the sake of this case study, we will run all the phases of RELOAD, thus checking all the Feature Selection, Training, Optimization and Evaluation checkboxes.  

We also proceed with a 10-fold sampling of the training set as widely suggested [34] in the literature.

## Path Box
The “Path” box should not need further adaptations. Only note that the default folder for datasets is specified as a “datasets” subfolder of the current directory. If the datasets the user wants to analyse is located in another folder, the user should either i) change the default path of RELOAD through GUI, or ii) move the files. 

## Data Analysis Box
Here the user can i) define the data loader(s), and ii) select algorithms. 

When a new data loader has to be defined, as it is the case for this kaggle dataset, pressing the “Create Loader” button in the “Data Analysis” box allows to choose a file name and opens the GUI in Figure 6. We filled the fields of the id_kaggle.loader loader in the figure as follows. 

The CSV files were put in datasets/intrusion_detection_kaggle folder: we specified train and test file in the TRAIN_CSV_FILE and VALIDATION_CSV_FILE items. Then, we chose to analyse the performances of RELOAD in identifying probe attacks in this dataset. Therefore, we FAULTY_TAGS fields to “probe” and the SKIP_ROWS fields to “dos”, “u2r”, “r2l”, or rather the remaining attacks we are not interested in. Note that labels are used in the training phase to rank anomaly checkers rather than being provided to algorithms, which work in an unsupervised fashion. We select 50 batches both for training and for validation i.e., RUN_IDS fields, considering batches of 200 data points, as specified by EXPERIMENT_ROWS. Lastly, we specified the LABEL_COLUMN containing labels in zero-based numbering, and the columns to be skipped (see SKIP_COLUMNS field in Figure 7).

To show the versatility of the tool, for this example we selected different algorithms as HBOS, KMeans and LOF, a sliding window algorithm (SPS), and a combination of two notoriously fast algorithms such as HBOS and KMeans. 

# Running RELOAD
When everything is set, the user should press the RELOAD! button on the bottom of the GUI. This will start the process of selecting algorithms and executing anomaly detection. When the process completes, RELOAD will open a window that summarizes results, as shown in Figure 7.

# RELOAD Outputs
The GUI containing the outputs of the experiments can be seen in Figure 7 and Figure 8. 

The first tab to be seen is the “Summary” tab: RELOAD shows a row for each couple <algorithm, data set> analysed. Each row reports on i) the data set, ii) the algorithm, iii) the most performing pair of selection policy and voting strategy, according to the target metric, iv) the percentage of labelled anomalies over all data points in the ED, and v) the score of the target metric. More in detail, this view allows to see which algorithm reached higher metric scores, or rather the optimal algorithm for the dataset or the system under investigation. In addition, for each sliding window algorithm the user selected (SPS in the example), RELOAD will show metric scores for each combination of selection policy and window size the user set through GUI.

As a side note, we can observe how in this case running HBOS and KMEANS algorithm together - combining anomaly checkers using either one of the two algorithms - allowed improving metric scores with respect to executing either HBOS or KMEANS independently. In addition, by looking at SPS results, it is easy to observe that the usage of wider sliding windows does not help SPS in identifying attacks i.e., the wider the window, the lower the F-Measure.

In addition, the GUI shows detail of all combinations of data sets and algorithms for the different selection policies and voting strategies. An example is in Figure 8: given the HBOS and KMEANS algorithm on our case study, it shows the metrics computed for the selection policies BEST 3, FILTERED 5, FILTERED 10 and the voting strategies ALL, HALF, 1. 

It is worth noticing that the voting strategy severely impacts the performance of the algorithm under evaluation. Intuitively, the 1 strategy reduces the amount of false negatives (FN); instead, achieving consensus among several anomaly checkers composing the ensemble, e.g., the ALL strategy, reduces the number of false alarms (FP). This can also be verified from the FN and FP columns in Figure 8 – see FILTERED 5 – ALL that does not have FPs, while FILTERED 5 – 1 does not have FNs.