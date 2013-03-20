## 3(H) Specifying Species: BactEPS

The _BactEPS_ species behaves just like the _Bacterium_ species, with one small change: capsular EPS is excreted continuously at a defined rate rather than during discrete events like for a Bacterium. During excretion, an agent will distribute any excreted EPS to neighbouring EPS agents of that type, or will create a new EPS agent if none are nearby. This new functionality requires specification of one additional parameter: the hydrolysis rate **kHyd**, which controls the rate at which capsular EPS is excreted to neighboring EPS particles.

![bactEPS](http://www.biosciences-labs.bham.ac.uk/kreftlab/idynomics/tutorial_images/bactEPS.jpg)

Besides this change the mark-up for _BactEPS_ is the same as for _Bacterium_.



***
### [Back to Specifiying Species](https://github.com/kreft/iDynoMiCS/wiki/Species) ###