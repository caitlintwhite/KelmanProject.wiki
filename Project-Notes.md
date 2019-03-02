This is a running document for keeping notes on important modifications, updates, or decisions made during the project. Be sure to note the date and your initials if make a note.

***
**2019 Mar 03, CTW**: 
* I switched abundance data for transect 7_2 and 7_7 in 2004 in the clean_bos_veg_dataset.R script. That script outputs a cleaned and corrected BOSMP xeric tallgrass dataset for Emily to use in her analyses. The modified transect column name is "transect_ID.clean".
* Because the veg dataset was remade, I updated and re-ran the following scripts: explore_bos_cwm_and_climate.R (CWM data table re-made and written out, figures in that script re-made and written out), analyze_bos_CWV.R (remade CWV tables and wrote out), CWM & CWV_models.R (updated links for reading in data tables).
* It was confusing to me whether the CWM_for_regression.csv and CWM_for_figures.csv files were the CWMs on the transect-level data or pooled data, so I modified the script that generates CWMs to be more specific in the name of the file when writing out the CWM table. If it was made with the pooled CWM, the csv file name has "pooled" in it. If it was made at the transect-level, the csv file name has "transect" in it.
* I uploaded the boulder climate dataset updated through 2018 (I made this yesterday) because it has several new variables we've been talking about in it: average maximum temperature during the growing season (avgtmax5), average minimum temperature during the growing season (avgtmin5), the day of year (doy) cumulative precip during the growing season reached 50% of total growing season precip (gs_halfprecip_doy), the calendar date of reaching 50% of total growing season precip (gs_halfprecip_date), and total precip by June 1 (june1_totalppt) [to see if there is any influence of more early season rainfall]. *Emily, you don't have to use any of these new variables, but they're there now if you ever want them.* 







