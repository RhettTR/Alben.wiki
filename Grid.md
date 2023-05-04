A grid is the set of points where counters/cards can be placed in a board game. The points have a snap-to feature that prevents the counters/cards from being placed anywhere else. The module designer must be able to specify such a grid.


There may be four different types of grid in a board game.

- No grid. Areas where counters/cards may be placed freely.
- Custom grid. Areas where grid points may be placed individually by the module designer.
- Square grid. Areas with a regular grid with a constant horizontal and vertical 
  spacing between grid points.
- Hexagonal grid. A regular grid with grid points in a hexagonal pattern.
  
Obviously, the no-grid type has no snap-to feature while the other have.



Grids exist in square areas. A board game may contain many areas with different types of grid. There may be different areas with the same regular grid but where the size of the grid is different. There can be connected square areas with the same type and size of grid. Such areas should be regarded as a single area. In this manner more complex (polygon) grid areas can be constructed. 


It must be possible to define separate areas with different types of grid on the board game map. It must be possible to place grid points in a custom grid area. It must be possible to define the grid points in square and hexagonal grid areas. And it must be possible to regard neighboring areas with the same grid type and size as one area.


The actual calculation of the areas and their grids can be in the C++ part of the engine. What the module designer needs is the ability to freely define the grid in each area of the map with a Luau call. 


---

For a hexagonal grid the module designer needs to be able to specify the size of a hex and the offset of the grid.

A hexagonal grid is defined uniquely by two numbers, what is called a and b in the illustration below.


![hex.jpg](https://github.com/RhettTR/Alben/tree/master/pilot/tests/grid/hex.jpg)
---
[Grid](https://github.com/RhettTR/Alben/tree/master/pilot/tests/grid)