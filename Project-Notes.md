This is a running document for keeping notes on important modifications, updates, or decisions made during the project. Be sure to note the date and your initials if make a note.

***
**2019 Mar 02, CTW**: 
* I switched abundance data for transect 7_2 and 7_7 in 2004 in the clean_bos_veg_dataset.R script. That script outputs a cleaned and corrected BOSMP xeric tallgrass dataset for Emily to use in her analyses. The modified transect column name is "transect_ID.clean".
* Because the veg dataset was remade, I updated and re-ran the following scripts: explore_bos_cwm_and_climate.R (CWM data table re-made and written out, figures in that script re-made and written out), analyze_bos_CWV.R (remade CWV tables and wrote out), CWM & CWV_models.R (updated links for reading in data tables).
* It was confusing to me whether the CWM_for_regression.csv and CWM_for_figures.csv files were the CWMs on the transect-level data or pooled data, so I modified the script that generates CWMs to be more specific in the name of the file when writing out the CWM table. If it was made with the pooled CWM, the csv file name has "pooled" in it. If it was made at the transect-level, the csv file name has "transect" in it.
* I uploaded the boulder climate dataset updated through 2018 (I made this yesterday) because it has several new variables we've been talking about in it: average maximum temperature during the growing season (avgtmax5), average minimum temperature during the growing season (avgtmin5), the day of year (doy) cumulative precip during the growing season reached 50% of total growing season precip (gs_halfprecip_doy), the calendar date of reaching 50% of total growing season precip (gs_halfprecip_date), and total precip by June 1 (june1_totalppt) [to see if there is any influence of more early season rainfall]. *Emily, you don't have to use any of these new variables, but they're there now if you ever want them.* 

**2019 Mar 05, CTW**: 
I cleaned up formatting in the github markdown document (CWM & CWV models.R) through the following actions:
* Adding code chunk labels and specified figure dimensions (e.g. fig.width = #, fig.height = #) immediately in line above ggplot call to create and print figures. You add a code chunk label and customize specs for that chunk of code through a line that starts "#+ (label), (specifications....)". All must go on that one line.
* I plotted the traits x drought and lagged drought metrics side-by-side, as we talked about. I did this through the 'plot_grid' function in the 'cowplot' package (if you don't have cowplot, will need to install and check out the online vignettes for it). The chunk label and specs that precede to two individual figures have a figure width specification wide enough to accomodate both figures plotted horizontally. Because they share y-axes, I removed the y-axis label for the figure that's plotted on the right-hand side (in R code: labs(y = NULL)). If units are also the same, you could remove the tick labels as well in the theme() call (e.g. theme(axis.ticks.y = element_blank()). 
* Emily, feel free to modify figure dimensions however you think looks best. Can insert text interpreting the plots and/or regression output tables by adding lines of text where the beginning of each line starts with #'. For example:

#' Here is some text interpreting my figure.\
#' Isn't this neat? Ecology is so cool. Big data is awesome.

#+ this is my chunk label, fig.width = 5, fig.height = 6\
cool_fig <- ggplot()...\
cool_fig

#' And here is the linear model result for the above figure:\
[chunk label not needed here because not plotting anything]\
cool_lm <- lm(y ~ x, data = best_dataset_ever)\
cool_lm

#' The above output shows.. yada yada yada. This is interesting because x, y, and z..

continue code below..







