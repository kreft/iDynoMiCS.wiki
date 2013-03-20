## 3(H) Specifying Species: ParticulareEPS

The final species currently defined in the general iDynoMiCS code is _ParticulateEPS_. This species is composed entirely of the _capsule_ particle type, and includes the parameters common to all species.

![particulateEPS](http://www.biosciences-labs.bham.ac.uk/kreftlab/idynomics/tutorial_images/particulateEPS.jpg)

This species often includes a hydrolysis reaction, which converts COD bound in EPS into soluble COD. Note that if a bacterium species includes a capsule of this species of _ParticulateEPS_, the EPS species MUST be defined first in the protocol file in order to avoid an error; because of this the example protocol files included in iDynoMiCS list _ParticulateEPS_ as the first defined **species**.

***
### [Back to Specifiying Species](https://github.com/kreft/iDynoMiCS/wiki/Species) ###