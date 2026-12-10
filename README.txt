3D Echo Anatomy Explorer v0.4 - Windows source

Build using the existing GitHub Actions workflow:
1. Upload/replace the contents of this folder in your GitHub repository.
2. Open Actions and run "Build portable Windows EXE".
3. Download the generated artifact ZIP and extract the portable EXE.

v0.4 changes:
- Adds 12 bottom-panel probe controls.
- Press once for a small adjustment; hold for continuous movement.
- Six translation directions: up, down, left, right, forward, back.
- Six orientation controls: rotate clockwise/counterclockwise, tilt up/down, rock left/right.
- Replaces the square plane helper and cone with a translucent fan-shaped ultrasound sector.
- Preserves free heart rotation, probe gizmo, sliders, reset controls, and signature.

Important anatomical limitation:
The bundled/downloaded heart model is an external surface mesh. It does not contain separately modeled chambers, septa, valves, or chordae. The fan sector and clipping controls cannot reveal anatomy absent from the mesh. A segmented internal-anatomy model is required for true internal echo views.

The project uses Electron and Three.js. No local Python installation is required; GitHub Actions performs the Windows build.
