3D ECHO ANATOMY EXPLORER — WINDOWS PORTABLE BUILD SOURCE

This folder is prepared to produce a portable Windows x64 EXE using GitHub Actions.
It does not require Python on the target Windows PC.

IMPORTANT CURRENT LIMITATIONS
- This is still prototype 0.1 and uses an external 3D model URL and Three.js CDN imports.
- An internet connection is required for the current model and rendering libraries.
- The model is a single external-heart mesh; internal chambers/valves are not separately selectable.
- The clipping plane is open and does not yet generate capped anatomical cut surfaces.

HOW TO BUILD THE EXE WITHOUT INSTALLING PYTHON OR NODE LOCALLY
1. Create a GitHub account if you do not already have one.
2. Create a new repository on GitHub.
3. Upload the CONTENTS of this folder to the repository (including the hidden .github folder).
4. Open the repository's Actions tab.
5. Select “Build portable Windows EXE” and click “Run workflow”.
6. When it finishes, open the workflow run and download the artifact named
   “3D-Echo-Anatomy-Explorer-Portable-Windows”.
7. Extract the artifact and double-click the .exe.

The generated EXE is a portable Electron app for Windows x64. Windows SmartScreen may
show an unknown-publisher warning because this prototype is not code-signed.
