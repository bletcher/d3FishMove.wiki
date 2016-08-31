###Overview###
The R package 'getWBData' accesses the raw data and uses a series of functions to extract and tidy the data.
Get the most recent version of getWBData using:
     `install.packages("devtools")`
     `devtools::install_github('Conte-Ecology/westBrookData/getWBData')`

Data are accessed for WB and SB in separate but parallel paths, then the data are combined for transfer to the web app.
Below 'XX' will stand for 'WB' or 'SB'

###These steps occur on **osensei** in the `getWBCoreDataForD3FishMove` subdirectory
Data flow steps:
1. 1_getXXCoreData.R
2. 2_prepareXXRawData.R
3. 3_getXXEnvData.R
4. 4_combineWatersheds.R

Output from these 4 steps is `dataWBSBForD3.RData` which contains the tables `cd` (coreData) and `envData`.

Move `dataWBSBForD3.RData` from osensei to felek in `/home/ben/d3FishMove/forceV4/selectWatershed/dev/`.

###These steps occur on **felek** in `/home/ben/d3FishMove/forceV4/selectWatershed/dev/`.
Data flow steps:
1. Run `createCSVFromDataWBSBForD3.R`. This creates coreDataOut.csv and envDataOut.csv. These get read into the app.
