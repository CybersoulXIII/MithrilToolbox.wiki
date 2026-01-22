## Format-related information
This is the primary file used for static mesh collisions (terrain and props). Contains a collision mesh (which can be made of multiple primitives when having various physical materials) and a bounding tree. 
This game (or the engine itself) uses the Bullet physics library to handle the physics-related operations. The BVHs found in these files are OptimizedBvh made from a TriangleMeshShape (which was made using quantized AABB compression).
## Conversion-related information
