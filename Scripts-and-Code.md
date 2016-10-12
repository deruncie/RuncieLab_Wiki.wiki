* [Best Practices for Scientific Computing](http://journals.plos.org/plosbiology/article?id=10.1371/journal.pbio.1001745)
* [A Quick Guide to Organizing Computational Biology Projects](http://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1000424)
* [R Style guide](https://google.github.io/styleguide/Rguide.xml)

Overall goals:

- every step of an analysis should be performed by scripts - from raw data file until paper figures and results
- raw data files should be preserved intact and serve as the entry point to analyses. Formatting, QC, etc should be done in scripts and documented. Temporary / intermediate files are fine, but before publishing, analyses should be run all the way from raw data
- scripts should be documented sufficiently to understand why each step was performed
- software should be made into packages when possible for re-use
- it can be helpful to set random seeds so that scripts are fully reproducible
- Rmarkdown can be use to write results sections of papers (or even whole papers)