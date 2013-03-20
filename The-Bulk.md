## 3(D) Defining the World: Bulk Compartments

A **bulk** is a perfectly mixed liquid compartment of the system, usually with a larger size than the extent of the simulated biofilm domain. For example, in a wastewater reactor the **bulk** would refer to the liquid volume being treated. The **bulk** will usually have a fixed volume, but the volume is not specified here; instead, the definition of the **computationDomain** addresses the **bulk** compartment volume.

![agent_State](http://www.biosciences-labs.bham.ac.uk/kreftlab/idynomics/tutorial_images/bulk.jpg)

The **isConstant** parameter sets whether the concentration in the **bulk** is assumed to be constant or is affected by the mass balance between the reactions occurring in the biofilm and the feed flow.  The two values for **isConstant** lead to two different **bulk** compartment behaviours:
* When **isConstant** is set to _true_, the concentration of each solute in the **bulk** will not vary in time, and will remain at its initial concentration (**Sbulk**, described below) for the entire simulation.
* When **isConstant** is set to _false_, the solute concentrations in the **bulk** will vary in time. In this case, you must specify the reactor dilution rate (parameter **D**) and the concentration of each solute in the feed flow (parameter **Sin**). The initial concentration of each solute will be set to the value specified in **Sbulk**. In addition, any of the solutes may be affected by a **pulseRate** parameter, described below.

The solutes listed in the **bulk** mark-up are taken from the previously-defined set of all solutes in the simulation, and any solutes not listed here are assumed to be zero in this **bulk**. Each solute is described by the **Sbulk, Sin, isConstant** and possibly the **Spulse** and **pulseRate** parameters. **Sbulk** sets the initial bulk concentration of that solute, and **Sin** the feed flow concentration of that solute. If **isConstant** is set to _true_ the concentration of the solute will remain constant even if the **bulk** **isConstant** parameter is set to _false_. The **pulseRate** parameter may be used to periodically spike the concentration to **Spulse** at the given rate.

Any solute called **pressure** is kept constant in the bulk because **pressure** is meant to be used for biomass spreading within the biofilm, and thus has no relevance in the bulk compartment.

***
### [Back to Defining the World](https://github.com/kreft/iDynoMiCS/wiki/Defining-the-World) ###