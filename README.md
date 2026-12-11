# brain-7T

An MPR explorer for the 7 Tesla ex vivo human brain scanned at 100 µm by Edlow et al.

- Axial, coronal and sagittal views linked by a crosshair, with a 3D cutaway that follows it.
- Opens straightened to the AC–PC line; hippocampal, brainstem and scanner orientations are one click away, and the crosshair handles swing the planes to any angle.
- The 200 µm volume loads into the page; 0.1 mm slices stream in for the straight AC–PC planes.
- Deep structures segmented by hand on this specimen (hippocampus, amygdala, fornix, mammillary bodies, caudate, putamen, globus pallidus externa and interna, nucleus accumbens, thalamus) and the ventricles with their foramina can be shown as surfaces in the 3D cutaway and outlined on the slices; hovering a slice names the structure under the pointer. They load only when switched on (`data/structs.js`, surfaces in native 0.2 mm voxel coordinates).

## Data and credit

All of the imaging comes from the team at the Athinoula A. Martinos Center for Biomedical Imaging, Massachusetts General Hospital, who scanned this whole brain for about 100 hours at 7 Tesla and released it to the public:

Edlow BL, Mareyam A, Horn A, Polimeni JR, Witzel T, Tisdall MD, Augustinack J, Stockmann JP, Diamond BR, Stevens A, Tirrell LS, Folkerth RD, Wald LL, Fischl B, van der Kouwe A. 7 Tesla MRI of the ex vivo human brain at 100 micron resolution. *Sci Data* 2019;6:244. [doi:10.1038/s41597-019-0254-8](https://doi.org/10.1038/s41597-019-0254-8)

Dataset: [doi:10.5061/dryad.119f80q](https://doi.org/10.5061/dryad.119f80q), public domain (CC0). This viewer is an independent teaching project and is not affiliated with the authors or MGH.

The synthesized FLASH25 volume is mapped to 8 bits (signal 10.5–58). The 200 µm volume is stored losslessly (WebP); the 100 µm AC–PC slices are AVIF at quality 68.
