# Purpose

Tour around the boundaries of a city/state/country.

# Algorithm

1. Find boundary box containing all vertices.
1. Give each vertex a cost based on the lowest distance of the boundary box.
1. Build a path by selecting a random neighbor with the lowest cost and not already in the path until a loop is found.
