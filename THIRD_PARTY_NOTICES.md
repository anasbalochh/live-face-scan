# Third-party notices

## Embedded in `index.html`

### GNM Head v4.0

- Source: https://github.com/google/GNM
- Licence: Apache License 2.0, see [licenses/GNM-LICENSE.txt](licenses/GNM-LICENSE.txt)
- **Changes made:** the head model data (template, triangles, landmarks, skinning weights, OpenXR blendshapes, and the identity and expression bases) was converted from the original `.npz` files to int8-quantized, delta-coded, gzip-compressed data. The OpenXR-to-expression conversion follows the method in Google's `openxr_to_pca_converter.py`.

### three.js r186

- Source: https://github.com/mrdoob/three.js
- Licence: MIT, see [licenses/three.js-LICENSE.txt](licenses/three.js-LICENSE.txt)

## Downloaded when the app runs, not included here

- **MediaPipe Face Mesh** (`@mediapipe/face_mesh` 0.4.1633559619), Apache License 2.0, loaded from jsDelivr when the camera or a file is used
- **Electron**, MIT, installed by `npm install`
