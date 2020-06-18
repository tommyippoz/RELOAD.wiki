# GUI Details
The RELOAD GUI helps setting parameters, selecting algorithms and data sets, and checking results. Here we report details about i) setup, and ii) results GUIs. The rest of the RELOAD interaction with the user is limited to configuration files e.g., the loaders, and to output files with results.

## Setup GUI

![reload_ui](https://github.com/tommyippoz/RELOAD/blob/master/RELOAD/doc/images/reload_ui.png)

### Setup Box

From top to bottom, the user performs the following actions. First, the user selects the target metric. Second, the output format is selected: the default option 'null' provides textual information, while the option GRAPH creates summarizing graphs. We do not detail here on this feature for brevity, but it just creates bar charts with the x-axis containing the data points, and the y-axis reporting the number of anomaly checkers raising an anomaly (a chart is created for each combination of algorithm, data set, voting strategy and selection policy). Note that this option is quite verbose and slows down RELOAD a lot, so try to avoid it unless you need very detailed information.

![fs_ui](https://github.com/tommyippoz/RELOAD/blob/master/RELOAD/doc/images/fs_ui.png)

Clicking the Feature Selection Strategies button opens the window above. This GUI describes the available feature selection strategies, allowing the user to choose the ones that suit the problem the most. Selecting more than one strategy leads applying each strategy sequentially according to the order specified by the user in the table. 
Then, strategies to aggregate the features/indicators that were selected at the previous step include: i) NONE, that does not combine selected features, ii) UNION, the aggregation of all the selected features as a composed indicator, iii) SIMPLE, that considers selected features individually (as in NONE) and also the UNION indicator, and iv) PEARSON, that considers selected features individually and creates a composed indicator if the Pearson correlation index between two or more features/indicators exceeds a given threshold that can be set by the user.

Training phase heavily relies on the setup of the k parameter for k-fold validation [34]. If the analysis targets sliding window algorithms, the size of the sliding window should be set (field Window Size). Moreover, the Sliding Policy field explains how to manage the sliding window, or rather how to decide if we want to add a novel data point and which data point in the window should be discarded. At the moment, two options are implemented: FIFO, the window always slides, replacing the oldest data point with the current one data set is read from top to bottom, and FIFO_Normal, that allows the window to slide as FIFO only if the current data point is evaluated as normal by the algorithm. This last strategy avoids polluting the sliding window – which is used by algorithms to learn the expected behaviour of the system – with anomalous data points.

Lastly, the selection policies and voting strategies are configured by opening a configuration file with the button Open Optimization Preferences: this file enlists the policies to apply e.g., BEST 3, FILTERED 10, along with the voting strategies e.g., ALL, HALF. 

### Paths Box
First, the user defines the path of the input folder, that is the root path of all the configuration files and folders described below. Then, the user selects: i) the  output  folder, which will contain all the results in CSV format; ii)  the configuration folder, which contains the loaders and the metrics configuration files; iii) datasets folder, that specifies where textual files (if any) of datasets are placed, and iv) the setup folder, that contains the data sets.

Then, the score folder is identified: it is used only for temporary storage of ranked anomaly checkers during computations. 

### Data Analysis Box
The user selects the algorithms, among the implemented ones, and the data sets, among those in the setup folder and that have a loader. When a new data loader has to be defined, as it is the case pressing the “Create Loader” button in the “Data Analysis” box allows to choose a file name and opens a GUI to specify key items of loaders. Depending on the type of the loader e.g., file, database, RELOAD allows the user to choose relevant items to extract data from the chosen data source. 

Once the data loader is defined, the user can choose the algorithms he wants to apply on such dataset(s). By clicking the “Add Algorithm” button, RELOAD opens a small window that allows choosing amongst all the available algorithms. Multiple algorithms, and combinations of two or more algorithm, may be selected through this GUI showed in Figure 5. Note that if one or more sliding window algorithms are selected, RELOAD will examine such sliding window algorithm(s) considering the sliding policy and window size values that the user can set through the GUI showed in Figure 4, box “Setup”.
On the bottom of the GUI, the Update button is used to refresh the interface whenever a configuration is modified, while the Run button starts the experiments.

![ml_ui](https://github.com/tommyippoz/RELOAD/blob/master/RELOAD/doc/images/metalearning_ui.png)

## Summary and Outputs GUI
RELOAD provides a main summary GUI, while producing many files that expand on specific aspects. More in detail, RELOAD creates, for each <dataset, algorithm> couple, files that report on i) the selected features, and the scores they reached on each feature/indicator selection strategy, ii) the combined indicators created, iii) the ranked anomaly checkers, the optimal voting strategy and anomaly threshold, if optimization is executed, and iv) a detailed list of the anomaly evaluations provided by each anomaly checker used for evaluation, along with the anomaly evaluation generated by the ensemble of checkers by using voting strategy and anomaly threshold. In addition, RELOAD creates detailed views of each combination of data loader and algorithm the user selected for the experiment. This detailed view shows metric scores of the algorithm on a given dataset by varying selection policy and voting strategy, both for training (and, when selected, optimization) and evaluation phases. Screenshots of the two GUIs can be found in the 'Sample Usage' page.