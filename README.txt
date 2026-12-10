3D Echo Anatomy Explorer v0.3

This update changes the main model to a complete, closed external human heart and adds:
- Trackball camera controls for unrestricted 3D viewing without polar-angle locking.
- A separate procedural 3D echocardiographic probe.
- Transform gizmo for moving and rotating the probe in 3D.
- Probe-face-driven clipping plane: the plane follows the probe's position and orientation.
- Numeric sliders for probe position and orientation.

IMPORTANT ANATOMICAL LIMITATION
The whole-heart model from Grab3D is a closed external surface. It is not a segmented internal atlas. The probe can control the clipping plane, but clipping this external-only mesh cannot reveal realistic chamber cavities, septa, or valve structures. Those require a separate segmented internal cardiac model in a later release.

MODEL AND LICENSE
Human Heart by Grab3D, CC0 1.0. Model page: https://grab3d.com/models/anatomy/human-heart/
The GitHub Actions workflow downloads the GLB and bundles it into the portable Windows build.

BUILD
Upload the contents of this folder to the existing GitHub repository, replacing index.html, main.js, package.json, README.txt, and .github/workflows/build-windows.yml. Run the workflow named "Build portable Windows EXE" under Actions. Download the artifact named "3D-Echo-Anatomy-Explorer-v0.3-Portable-Windows".

Internet is required for the Three.js modules loaded from jsDelivr. The heart GLB is bundled locally.
