## Format-related information
This file type contains mesh data and bone data (if the mesh is skinned). Both texture and material data are stored externally in other file types.
### File structure
* Header
* Table of Contents
* Joint name buffer
* Bone index buffer
* Bone buffer
* Local matrices
* World matrices
* Meshes (descriptor blocks)
* Mesh groups (descriptor blocks)
* Vertex buffer
* Index buffer
* Vertex attributes buffer (descriptor blocks)
### Visibility grouping
The game meshes contain a value that can make them visible or hidden. The most notorious example of this would be the Lann and Reynn gauntlets, which only appear in battle. Their models actually contain two versions of the arm (unarmed and with equipment), and have a visibility value (exposed as a Custom Property called VISNUM in the GLTF export) of 100 and 101, which by game code makes them toggeable. The rest of meshes of their models have the value of 0 (which means always visible).

## Conversion-related information
### Important bits
* A Blender version that contains the newer GLTF exporter is required (4.0+) for the export process to not lose data.
* These GLTF exporter options need to be selected for the export process to work correctly:
<img width="287" height="494" alt="mesh_gltf_export_params" src="https://github.com/user-attachments/assets/5b493d12-07eb-49c7-b504-07cc08905017" />

* You need to follow the naming convention when reparenting or adding new meshes or groups to the model
* Meshes need to be reparented to the empty objects (because, while Blender currently supports exporting the full hierarchy, has troubles with its import).
<img width="197" height="413" alt="image" src="https://github.com/user-attachments/assets/f4ea65e0-b3f2-45c2-9b85-e2c41a4ae05e" />

### Naming convention
Converted meshes and mesh groups (empty objects in Blender) follow a simple naming convention:
* model_group#N
* model_group#N_mesh#N

Material names are the same as their internal ID, so they should be untouched. When adding a new material, the next natural number should be used for the name.