# Group Medians
Group medians allows the user to take a set of observations and determine the median value. This functionality is a critical step in metabolomics analysis as demonstrated by the June Lab at Montana State University. 

### Functionality 
Currently this button allows the user to input a file containing the observations input to MetaboAnalyst and determine the appropriate groups and medians of those groups. 
<strong>WARNING!!!!!</strong>
Currently you must go into GUIUtils.py and find the function group medians and change the mediansCSV.to_csv('/location/ of/Medians.csv',columns=medianList,index =False) to mediansCSV.to_csv('/path/to/save/location/savefile_medians.csv',columns=medianList,index=False). **Further,** the user needs to make sure and add a column of median retention times to the output .csv file otherwise the user will lose this data once the create clustergram, ensemble clustering, compare linkage functions, or minimum spanning tree functions are called on this excel sheet. 