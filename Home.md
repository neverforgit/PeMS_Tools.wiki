# Introduction
## Motivation
As transportation planners and engineers have begun to focus more on freeway commute reliability, it has become necessary to analyze large time spans of data over continuous lengths of road.  

The Caltrans PeMS website provides good graphical tools for analyzing individual vehicle detector stations, but lacks many features:  

1.	Ability to measure variability at a sufficiently granular level to calculate reliability metrics.
2.	Robust data quality filtering methods.
3.	Convenient bulk download options.  

The PeMS_Tools project addresses these issues. I have written everything with the intention of working with the 5-minute rollup data as the “raw” source. A big goal is to go from a simple linear trend line (e.g. average hourly speed) to something that captures variability.  

![](https://goo.gl/photos/AWvNZXnGhQMuC7hX8)

## Database-free Design
The end users for the data output are planners and engineers across various agencies and companies. These users may have different internal database systems and / or mainly use Excel. As such, PeMS_Tools produces nested folders of CSV files that follow a strict structural schema, but are accessible to any user. 

## Instructions
For now, [instructions.docx]( https://github.com/neverforgit/PeMS_Tools/blob/master/Instructions.docx) is the only written guidelines. It only covers the processing of batch downloading. Hopefully I will fill this in (AAC 16/08/03).
