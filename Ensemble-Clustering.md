# Ensemble Clustering
Ensemble clustering is the crown jewel of this clustering GUI. Using this button the user can confidently and rapidly go from an original data set to a validated clustering solution. Currently, this button incorporates three linkage functions (single, average, and complete) and four distances measures (euclidean, squared euclidean, cosine, and chebyshev) to perform the ensemble clustering. **Coming Soon**: Ensemble clustering will validate the appropriate number of clusters through Minimum spanning tree analysis and validation and use the result to correctly select the number of clusters for creation of the co-occurrence matrix.
### Functionality
As mentioned above currently there are 12 clusterings used to create the ensemble clustering. However, if you would like to add to this you can by going into the GUIUtils.py function and updating the linkageList and distList under the ensembleClustering function. The Scipy library offers four linkage functions and a wide variety of distance measures to choose from any and all of these are available to the user and can be used to create their wanted clustering parameters. 
**NOTE:** Ward only allows the use of the euclidean distance measure. 

## Available Linkage Functions and Distance Measures
### Linkage Functions
* Single
* Complete
* Average
* Ward

### Distance Measures
* Euclidean
* Squared Euclidean
* Cosine
* Chebyshev
* Minkowski
* Cityblock
* Standardized Euclidean
* Correlation
* Hamming
* Jaccard
* Canberra
* Braycurtis
* Mahaloanobis
* Yule
* Matching
* Dice
* Kulsinsi
* RogerStanimoto
* RussellRao
* SokalMichener
* SokalSneath
* Wminkowski