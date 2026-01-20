## Format-related information
This file type contains mesh data and bone data (if the mesh is skinned). Both texture and material data are stored externally in other file types.


## Conversion-related information
* A Blender version that contains the newer GLTF exporter is required (4.0+) for the export process to not lose data.
* These GLTF exporter options need to be selected for the export process to work correctly:
<img width="287" height="494" alt="mesh_gltf_export_params" src="https://github.com/user-attachments/assets/5b493d12-07eb-49c7-b504-07cc08905017" />

* Meshes need to be reparented to the empty objects (because Blender currently only supports exporting the full hierarchy, but has trouble with its import)
<img width="197" height="413" alt="image" src="https://github.com/user-attachments/assets/f4ea65e0-b3f2-45c2-9b85-e2c41a4ae05e" />
