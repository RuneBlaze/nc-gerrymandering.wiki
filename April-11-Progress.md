# What we have so far

Progress report, April 11, 2019.

## Reverse Search

We have two reverse search algorithm implemenations that are confirmed to be working on small graphs for enumerating connected subgraphs. See the GIF below for the demo for one of the reverse search implementations.

![gerrymandering_-_personcountyvancecountywarrencountygranvilleprecinct](https://user-images.githubusercontent.com/18612525/55975675-7d440d00-5c58-11e9-91e9-0d140c435af2.gif)

## The Planar Graph

We currently have the code to convert the shapefiles and data given to us into annotated (with population, votes, geometric information) planar graphs representing a single district to be fed into the reverse search algorithm. The code is in this repo.

The data given (adjacency list, populations, voting data, and point sets) were parsed using ad hoc CSV parsers, pandas, and pyshp (for parsing shape files). Geometric operations (for annotating geometric information such as area of the precinct, convex hull, minimum enclosing circle) were calculated using the shapely library.

Below are two plots generated using the annotated planar graph (using the Cumberland district data):
 1. Plot of the polygonal boundaries of all the precincts
 2. Simple plot of all the nodes and edges of the planar graph, showing connectivity between precincts

<img src="https://user-images.githubusercontent.com/18612525/55975951-183ce700-5c59-11e9-8e90-76b8c936b1d4.png" width="500px">

<img src="https://user-images.githubusercontent.com/18612525/55975954-1a06aa80-5c59-11e9-805f-741c1d8fef09.png" width="500px">

