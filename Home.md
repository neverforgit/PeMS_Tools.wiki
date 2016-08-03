# Introduction
## Motivation
As transportation planners and engineers have begun to focus more on freeway commute reliability, it has become necessary to analyze large time spans of data over continuous lengths of road.  

The Caltrans PeMS website provides good graphical tools for analyzing individual vehicle detector stations, but lacks many features:  

1.	Ability to measure variability at a sufficiently granular level to calculate reliability metrics.
2.	Robust data quality filtering methods.
3.	Convenient bulk download options.  

The PeMS_Tools project addresses these issues. I have written everything with the intention of working with the 5-minute rollup data as the “raw” source. A big goal is to move analysis from a simple linear trend line (e.g. average hourly speed) to something that captures variability. 

For example, below we see the density of speeds observed at a single location over all Tuesday, Wednesday, and Thursdays in 2015. Although the mean trend line would indicate this link performs close to the speed limit during morning and evening peaks, we see that on many days, the speed actually approaches zero. 

![](https://lh3.googleusercontent.com/d9wb3FEi9035d6DccsMmlLSiVa6U7KfTj9E5nUehy_j6PgkNqr-rJWHMXfNFhwnwkmw66fxNOawDbxXLpRG6uCX6OK38r3YNVk32k7UsAY3X95pY62XyjQgV5HHKt364Z8FK6xMRagt2dtRyHwOXeP_zvlJWd2WdH42ipzVi-ZwGlO5SYraX2KRJemY4V5i5UiX9vJgi8AZds_u2QPB4LW2Sc-bv1kVoKQCIRmYoaX2TM7IEGWCA8Xr7xzobE4krNbYQNMrKglke3p2Bd01-YzqS90ZPzMEHInT5mkWuZoJ0SreuREUaGOKP-BxF9DfF9H4y4ZrUBmxQWYqnPptmTezKq0YSR6OaX1OwOp2QIRMwEpfhoP63FSVUj19vHkcXs5rlzi_2CScHDS_n_ya1N4ZGzIcS0oiaFdx5vcQkbUF-MsaXUBvz7jS2EQZ0za2AMHyhRYtFLyPuFhG6rUb07bPhfDoux2tqBGVhD3hAUABOGhsXE9Gs8ydA_L9-l198myj06GaSdMGlIffYZHEt9EIY-w1ETe2V0dyVAsdv4db4VpwVVY-AWpIZe-kgLjAPpL0-J1q0NmmdLWnQD760kIQAZvOEquJD=w758-h560-no)

## Database-free Design
The end users for the data output are planners and engineers across various agencies and companies. These users may have different internal database systems and / or mainly use Excel. As such, PeMS_Tools produces nested folders of CSV files that follow a strict structural schema, but are accessible to any user. 

## Instructions
For now, [instructions.docx]( https://github.com/neverforgit/PeMS_Tools/blob/master/Instructions.docx) is the only written guidelines. It only covers the processing of batch downloading. Hopefully I will fill this in (AAC 16/08/03).
