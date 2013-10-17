Most real-life systems modelled by iDynoMiCS are far too large for it to model the biofilm in its entirety, and so we instead use a small, representative area and scale up. Specific area is the ratio between the total surface on which the biofilm in the system can grow and the volume of the bulk: it is used to scale the magnitude of the effect that differences in solute concentrations in the bulk and in the representative biofilm have on one another. The model bulk is also representative of the system bulk, although this is less of an issue as we only deal with concentrations. Obviously, if solute concentrations in the bulk are fixed then specific area has no effect.

Specific area is comparable to surface-to-volume ratio: at least on iDynoMiCS developer was taught in primary school that polar bears try to minimise this to keep themselves warm, whereas elephants and their ears do the exact opposite!

Consider a cuboid bioreactor with side length 1 metre: the volume of this bioreactor is 1 m<sup>3</sup> and the area available for biofilm growth is 6 m<sup>2</sup>, meaning that the specific area is 6 m<sup>2</sup>m<sup>-3</sup>.

![My Unicorn](https://dl.dropboxusercontent.com/u/106663136/forum_posts/specificArea_diagram_large.png)

In a smaller bioreactor of side length 0.1 m, the volume is now 0.001 m<sup>3</sup> and the area available for biofilm growth is now 0.06 m<sup>2</sup>, meaning that the specific area has increased 10-fold to 60 m<sup>2</sup>m<sup>-3</sup>.

![My Unicorn](https://dl.dropboxusercontent.com/u/106663136/forum_posts/specificArea_diagram_small.png)

Carrier surfaces within the bioreactor may also increase the specific area. If we added 10 solid cubes of side length 0.1 m to bioreactor with side length 1 m, the bulk volume would decrease by just 0.01 m<sup>3</sup> but the area available for biofilm growth would increase by 0.6 m<sup>2</sup>, making the specific area 6.67 m<sup>2</sup>m<sup>-3</sup>.

![My Unicorn](https://dl.dropboxusercontent.com/u/106663136/forum_posts/specificArea_diagram_carrier.png)

### Notes for developers:
In the iDynoMiCS source code specificArea belongs to, and is set by, `simulator.geometry.Domain`. However, it is called in `simulator.geometry.Bulk` by `updateBulkByReaction()` (itself called by `updateBulk()`) and by `updateBulkByGradient()` (never called).
In `updateBulkByReaction()` the rate of change of a solute concentration in the bulk is _dS/dT = D*( S<sub>in</sub> - S) + (**total biofilm reaction rate**)_. The total biofilm reaction is calculated as the average reaction rate over the biofilm domain, multiplied by the height of the domain (i.e. the average contribution of a column of biofilm), and then multiplied by the specific area.

Instead of scaling by size from the model biofilm to the system biofilm, applying the specific area, and then scaling by size in the other direction, we take the shortcut of just applying the specific area between the model biofilm and the system biofilm.

![My Unicorn](https://dl.dropboxusercontent.com/u/106663136/forum_posts/specificArea_concept_diagram.png)