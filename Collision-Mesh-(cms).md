## Format-related information
This is the primary file used for static mesh collisions (terrain and props). Contains a collision mesh (which can be made of multiple primitives when having various physical materials) and a bounding tree.
 
This game (or the engine itself) uses the Bullet physics library to handle the physics-related operations. The BVHs found in these files are OptimizedBvh made from a TriangleMeshShape (which was made using quantized AABB compression).
### File structure
* Header
* Table of contents
* Vertex buffer
* Index buffer
* Reserved block #0 (empty, non-fixed size)
* Reserved block #1 (empty, non-fixed size)
* Bounding tree (Bullet Physics data)
* Boundaries (min, max)
* Physical material index count
* Physical material name buffer 
## Conversion-related information
