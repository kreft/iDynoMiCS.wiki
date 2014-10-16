> ### solveDiffusion by Simulator invokes: 

# stepSolveDiffusion (the core-method of the diffusion-Solver)

### resetMultiGrid:
this method sets every computational Grid to 0 (Grids, that are not used over the whole simulation, but just refilled and computed for interation-steps)

### solveCoarsest: 
solves the Grid on the coarsest level by resetting the values to sBulk(out of computation) or the former timestep-value (always saved at the end of Solving) and then relaxing the Grid.

### setSoluteGridToBulk (bzw LastTimeStep)
sets the values to those of the last timestep for computed points (boundary layer and biomass) and to bulk for non-computed points (perfectly mixed medium above the boundary-layer).

### relax: 
(confusing, because there are 2 methods called relax) this method basically just updates 	UpdateReacAandDiffRate and then invokes the "real" relax.

### UpdateReacAndDiffRate:
sets the values of the solutes in the neccessary computational grids to their real value.

### ApplyReaction

### ComputeUptakeRate
solves the uptake-rate according to the kinetics specified in the solver

### relax: (on _solute(order) )
> This is actually relaxing  -> "solving" the current grid. 

calculates h (factor, accounting for different grid-sizes) and h2i -> for computing L-Operator.
takes an element of the grid, that is in boundarylayer or biomass-domain and sets up the neighbouring elemts, (fillDiff) using h2i for computeLop (L-Operator) and computeDiffLop (derivate) 
> (lop & dlop are basically the diffusive values)

computes the residual (res) out of lop, _rhs and dlop and
substracts the residual from the conc-Grid.
negative concentrations get set to zero.

### initLoop:
interpolates from solved coarsest grid to one grid finer and sets _rhs to 0

### [V-Cycle begins]

### relax: (multiple relaxations, determined by nPreStep)
relaxes the fine grid, created by initLoop

# downward 1:
retricts the fine grid back to the coarse Level.
Computes the residual of itemp on fine order and restricts it to coarse order

### updateReadAndDiffRate

# downward 2:
Does Error-Calculation and restricts to one level coarser.
Sets the truncation-error (only on first call)

### computeResidual:
computes the L-operators for itau and fills the grid with them

substract itemp (computed in downward 1) from itau

### restricstBoundaryLayer:
restricts rhs to coarse order (sould be 0, so its just for the dimensions)

now add the itau-Grid to rhs

### solveCoarsest:
Grid gets resettet and solved on coarsest Level another time. This overwrites the coarse grid, previously generated. (explained later)

# upward:
restricts the fine grid (from first solved coarse grid) and writes it into itemp.
This itemp gets substracted from the second solved coarse Grid, which makes it something 
like a delta-conc of the two solved coarse grids.
This delta-conc gehts interpolated and written into itau.
Itau gets added to the fine solution of the conc-grid, so its basically: 
"conc+"interpolated"(delta-conc)"

### truncConcToZero: 
all negative Concentrations get set to 0

### relax: (multiple relaxations, determined by nPosStep)

### updateReacAndDiffRate

### breakCycle

computes the residual ("rest-diffusion") of itemp and substracts the rhs "actual values" from it.
Basically making it a delta of another Diffusion-step with current values.
Then, it computes the norm of that matrix for the residual of it, 
that gets compared to the tuncationError (made by downard 2). 
If res is sufficiently low, the loop breaks and the solver finishes.

### UpdateBulk
bulk-grid-points get set back to bulk-value



> # Notes
> (The residual is computed servereal times, while the quite similarly calculated truncation-error is only computed once. The Truncation-Error gives a raw value for the reachable precision (epsilon) and once the change of the concentration (the residual of itemp) is smaller than that error, the solution is sufficiently convergent)

> (the addition ...BoundaryLayer in a Method just tells, that the Boundary Layer is recognizes before computing. One should always use these methods, because otherwise the programm always computes the whole domain, but for some cases, the Definition of the bl-Grid might be worth looking at)

> loop: the vCycle solves the Equation on two orders. Itemp, itau and rhs are getting preserved, when the Grid is solved in the same level multiple times. 
> When solution isn't convergent enough (res/truncerror), the Solver goes one step higher

> order: inner counter of the methods in the loop
> outer: the upper border of the loop
> maxorder: the absolute border for the solution

> the loop at additional attempts:(example with outer=2)
> the loop sets in after solveCoarsest:
> initloop with one order higher -> order 2 gets set
> relax order 2
> restrict to order 1 (makes sense here)
> order -1 (order now 1)
> relax 1
> restrict to 0 (doesn't make sense here, but the computation is so small, that the if-statement would cause > more confusion, than it would benefit the code)
> order -1 (order now 0) -> while-statement not longer met -> break

> solveCoarsest

> upward with order++, until order = outer