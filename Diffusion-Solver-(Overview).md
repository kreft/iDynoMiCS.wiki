> ### solveDiffusion by Simulator invokes: 

# stepSolveDiffusion (the core-method of the diffusion-Solver)

> following are the methods that are invoked by stepSolveDiffusion and make up the solver

### resetMultiGrid
this method sets every computational Grid to 0 (Grids, that are not used over the whole simulation, but just refilled and computed for interation-steps)

### solveCoarsest 
solves the Grid on the coarsest level by resetting the values to sBulk(out of computation) or the former timestep-value (always saved at the end of Solving) and then relaxing (Matrix-relaxation-method) it.

## setSoluteGridToBulk (bzw LastTimeStep)
sets the values to those of the last timestep for computed points (boundary layer and biomass) and to bulk for non-computed points (perfectly mixed medium above the boundary-layer).

# relax
(confusing, because there are 2 methods called relax) this method basically just updates 	UpdateReacAandDiffRate and then invokes the "real" relax.

## UpdateReacAndDiffRate
sets the values of the solutes in the neccessary computational grids to their real value.
(Overall, or computed during last step)

### ApplyReaction
invokes ComputeUptakeRate

### ComputeUptakeRate
solves the uptake-rate according to the kinetics specified in the solver. Influenced by specific growrthrate, substrate-concentration and existing biomass.

## relax
> This is actually relaxing  -> "solving" the current grid. 

Calculates h (total size of the System in µm / number of grid-elements) and h2i -> for computing L-Operator.
Takes an element of the grid, that is in boundarylayer or biomass-domain and sets up the neighbouring elemts, (fillDiff) using h2i for computeLop (L-Operator) and computeDiffLop (derivate)

> (lop & dlop are basically the diffusive computations)

computes the residual (res) out of lop, _rhs and dlop and
substracts the residual from the conc-Grid.
negative concentrations get set to zero.

### computeLop (1D-Case)
Formula: 
0,5x(**diff**[point]+**diff**[below]) x (**Value**[point]-**Value**[below]) + 0,5x(**diff**[point]+**diff**[above]) x (**Value**[point]-**Value**[above]))-**Reaction**[point]

Basically makes the Average of the Diffusivity between two neighbouring Points and multiplies it by the Concentration-Difference of the two points. The Reaction is substracted from that value, because that would be the uptake of the cells at that particular point
> diffLop is just the derivate of that formula, derived by the Concentration

## initLoop
interpolates from solved coarsest grid to one grid finer and sets _rhs to 0
(so _rhs is only preserved inside one V-Cycle)

> [V-Cycle begins]

## relax (multiple relaxations, amount determined by nPreStep)
relaxes the fine grid, created by initLoop

# downward 1
retricts the fine grid back to the coarse Level.
Computes the residual of itemp on fine order and restricts it to coarse order

### updateReadAndDiffRate

# downward 2
Does Error-Calculation on fine grids (_itemp & _itau) and restricts them to one level coarser.
Sets the truncation-error (only on first call)

### computeResidual
computes the L-operators for _itau and fills the grid with them

substract _itemp (computed in downward 1) from itau

### restricstBoundaryLayer
Restricts _rhs to coarse order (sould still be 0, so its just for the dimensions).

Now add the _itau-Grid to _rhs

### solveCoarsest
Grid gets resettet and solved on coarsest Level another time. This overwrites the coarse grid, previously generated. (explained later)

# upward
Restricts the fine grid (from first solved coarse grid) and writes it into itemp.
This itemp gets substracted from the second solved coarse Grid, which makes it something 
like a delta-conc of the two solved coarse grids.
This delta-conc gehts interpolated and written into itau.
Itau gets added to the fine solution of the conc-grid, so its basically: 
"conc+"interpolated"(delta-conc)"

## truncConcToZero
all negative Concentrations get set to 0 (should be very close to zero anyway, so negative Concentrations are just a matter of accuracy)

## relax (multiple relaxations, amount determined by nPosStep)
relaxes fine Grid again

## updateReacAndDiffRate
for next timestep

### breakVCycle

computes the residual ("rest-diffusion") of itemp and substracts the _rhs "actual values" from it.
Basically making it a delta of another Diffusion-step with current values.
Then, it computes the (euclidian) norm of that matrix for the residual of it, 
that gets compared to the tuncationError (set by downard 2). 
If res is sufficiently low, the loop breaks and the solver finishes.

### UpdateBulk
bulk-grid-points get set back to bulk-value



> # Notes

> Reminder: **maxOrder** would be the **finest** Grid, while **order=0** is the **coarsest**
>
> (The residual is computed servereal times, while the quite similarly calculated truncation-error is only computed once. The Truncation-Error gives a raw value for the reachable precision (epsilon) and once the change of the concentration (the residual of itemp) is smaller than that error, the solution is sufficiently convergent)

> (the addition ...BoundaryLayer in a Method just tells, that the Boundary Layer is recognizes before computing. One should always use these methods, because otherwise the programm always computes the whole domain, but for some cases, the Definition of the bl-Grid might be worth looking at)

> loop: the vCycle solves the Equation on two orders. _Itemp, _itau and _rhs are getting preserved, when the Grid is solved in the same level multiple times. 
> When solution isn't convergent enough (res/truncerror), the Solver goes one step higher -> solves one additional finer order. 

> order: inner counter of the methods in the loop
> outer: the upper border of the loop
> maxorder: the absolute border for the solution

> ## Loop at additional attempts (example with outer=2).
> * The loop sets in after solveCoarsest.
> * Initloop with one order higher -> order 2 gets set.
> * Relax order 2.
> * Restrict to order 1 (makes sense here)
> * Order -1 (order now 1)
> * Relax order 1
> * Restrict to order 0 (doesn't make sense here, but the computation is so small, that the if-statement would cause more confusion, than it would benefit the code)
> * Order -1 (order now 0) -> while-statement not longer met -> break
> * solveCoarsest
> * upward with order++, until order = outer