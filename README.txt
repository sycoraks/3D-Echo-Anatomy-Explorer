3D ECHO ANATOMY EXPLORER v0.2.0

Windows portable build source.

This release switches from the earlier external-heart-only mesh to a high-detail pre-opened cardiac cutaway model. The model is downloaded automatically during the GitHub Actions build and bundled into the portable EXE.

Model source: Grab3D, Human Heart Cutaway
https://grab3d.com/models/anatomy/human-heart-cutaway/
License: CC0 1.0 (public domain dedication)

The model listing describes open chambers, valve leaflets, chordae tendineae, and great vessels. It is a single cutaway teaching asset, not a fully segmented atlas: independent per-structure selection/hiding is not included in v0.2.

Build requirements are installed automatically by GitHub Actions. No Python or Node.js installation is required on the user's Windows PC.

To build:
1. Upload/replace the project files in the GitHub repository, preserving .github/workflows/build-windows.yml.
2. Open Actions.
3. Select Build portable Windows EXE.
4. Click Run workflow.
5. Download the artifact after the run succeeds, extract it, and run the EXE.

The application loads Three.js modules from jsDelivr, so an internet connection is currently required for the rendering libraries. The heart model itself is bundled inside the EXE.

Educational visualization only; not for clinical diagnosis or measurement.
